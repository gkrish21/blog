---
layout: post
title: "Learning journal: chunking is the silver layer of RAG"
date: 2026-12-30 21:30:00 -0600
tags: [learning-journal, ai-engineering, rag, python]
---
I'm learning retrieval-augmented generation (RAG), and my first lesson was about chunking. It turned out to be a familiar data engineering problem: clean and shape the data before anyone queries it.

## The idea

RAG finds relevant text and gives it to a model along with the question. We don't search whole documents. We split them into smaller pieces, called **chunks**, and search those.

```
Bronze        Silver       Gold
raw docs -->  chunks  -->  embeddings + index
                                 |
question -->  search  -->  top chunks  -->  LLM  -->  answer
```

An **embedding** is a list of numbers that represents the meaning of a text, so that similar texts can be found.

## How a bad cut changes the answer

Say a runbook contains this rule:

> Never retry a load that failed on schema mismatch. Page the on-call engineer instead.

Someone asks, "Should I retry a load that failed on schema mismatch?" The simplest approach is to cut the text every so many characters:

```python
def fixed_chunks(text, size=100, overlap=0):
    step = size - overlap
    return [text[i:i + size] for i in range(0, len(text), step)]
```

Here is the top search result for three ways of chunking a small test runbook:

- **Every 100 characters:** `Never retry a load that failed on`. The rule is cut in half.
- **With a 30-character overlap:** `r retry a load that failed on schema mismatch.` The word "Never" was cut, so it now reads like advice to retry.
- **By heading:** the whole rule, with its section name.

Overlap lowers the risk of a bad cut but doesn't remove it. Splitting on headings follows the structure the author already gave the document:

```python
def section_chunks(text):
    title, *sections = text.split("\n## ")
    title = title.lstrip("# ").strip()
    return [f"{title} > {s}" for s in sections]
```

## Long tables need their header

Now take a bond document with a 200-row call schedule, split every 20 rows. Only the first chunk has the column names. The others look like this:

```
2038-06-01 | 101.99
```

My first answer was to add the header to every search result. That helps the model read the rows, but it comes too late to help the search. Search can only match text that was indexed, so the title and header must be added **before** indexing:

```
Bond 2045A > Call schedule
call date | call price
2038-06-01 | 101.99
```

In a small word-matching test, this raised the right chunk's score from 0.04 to 0.42.

## Partition chunks, as we do in Spark

There was one more problem. For the question "What is the call price in June 2038?", every table chunk got the same score, because they all had the same title and header.

The fix is one I know from Spark: partition by date. Make one chunk per year, and store the year next to the text:

```python
from itertools import groupby

def chunks_by_year(rows):  # rows must be sorted by date
    chunks = []
    for year, group in groupby(rows, key=lambda row: row[:4]):
        text = "\n".join([TITLE, HEADER, *group])
        chunks.append({"year": int(year), "text": text})
    return chunks

chunks = chunks_by_year(ROWS)
# Filter first, then search what is left.
matches = [c for c in chunks if c["year"] == 2038]
```

`ROWS` holds the table rows as text, and `TITLE` and `HEADER` are the two lines shown above. The filter takes 17 chunks down to 1. It is the same idea as partition pruning: skip the data that can't contain the answer.

In a real system, the year is stored as **metadata** in the vector index, and something has to read "2038" from the question to set the filter.

## What I'm taking away

1. A chunk should make sense on its own.
2. Split on structure first, and use size limits only when a section is too long.
3. Add the title and header before indexing, not after search.
4. Store fields such as dates as metadata, so that search can filter on them.

My tests matched words instead of using a real embedding model, so the scores only illustrate the idea.

## References

- [Chunk large documents for vector search](https://learn.microsoft.com/azure/search/vector-search-how-to-chunk-documents) (Azure AI Search). It suggests starting at 512 tokens with 25% overlap.
- [Add a filter to a vector query](https://learn.microsoft.com/azure/search/vector-search-filters) (Azure AI Search)
- [Contextual retrieval](https://anthropic.com/research/contextual-retrieval) (Anthropic), on adding context to chunks before indexing
