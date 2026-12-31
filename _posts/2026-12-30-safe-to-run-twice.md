---
layout: post
title: "Make your data pipeline safe to run twice"
tags: [data-engineering, python, sql]
---
Sooner or later, a scheduled data job will run twice. The scheduler retries after a timeout, someone reruns yesterday's load to fix a bug, or a network error hides the fact that the first run worked. The useful question is what your tables look like afterwards.

If the answer is "the same as after one run", the job is **idempotent**. It is one of the most useful properties a pipeline can have, and it often takes only a small change.

## The version that breaks

Here is a daily load that adds a day of orders to a table:

```python
def load_day(conn, day, rows):
    conn.executemany(
        "INSERT INTO orders (order_id, day, amount) VALUES (?, ?, ?)",
        [(r["order_id"], day, r["amount"]) for r in rows],
    )
    conn.commit()
```

Run it once and it is correct. Run it twice and, unless the table has a unique key, every order for that day is counted twice. Nothing fails, so the first sign of trouble may be a sales total that looks too good.

## Fix 1: replace the whole day

If each run has the complete data for a day, delete that day and write it again in one transaction:

```python
def load_day(conn, day, rows):
    with conn:  # commits on success, rolls back on an error
        conn.execute("DELETE FROM orders WHERE day = ?", (day,))
        conn.executemany(
            "INSERT INTO orders (order_id, day, amount) VALUES (?, ?, ?)",
            [(r["order_id"], day, r["amount"]) for r in rows],
        )
```

The transaction matters. Without it, a crash between the delete and the insert leaves you with an empty day until someone notices and reloads it.

This also handles rows that disappeared from the source, because the old copy of the day is gone.

## Fix 2: update by key

If each run has only new or changed rows, replacing the day would lose data. Give the table a primary key and use an upsert instead:

```sql
INSERT INTO orders (order_id, day, amount)
VALUES (?, ?, ?)
ON CONFLICT (order_id) DO UPDATE SET
    day = excluded.day,
    amount = excluded.amount;
```

This syntax works in SQLite and PostgreSQL (PostgreSQL drivers use a different placeholder from `?`). Many data warehouses offer `MERGE` for the same job.

The catch is that an upsert never removes anything. If an order is deleted at the source, your copy stays until you handle deletes separately.

## Watch for the hidden clock

A job can have a perfect write step and still give a different answer on the second run, because it asks what time it is:

```python
day = date.today() - timedelta(days=1)
```

Rerun Monday's failed job on Wednesday and it loads Tuesday. Pass the day in as an argument, so that a rerun means "do that day again" and not "do whatever yesterday is now".

## A test worth writing

You can check all of this with one small test: load the same data twice and compare.

```python
def test_load_is_safe_to_run_twice(conn):
    rows = [{"order_id": 1, "amount": 20}, {"order_id": 2, "amount": 35}]

    load_day(conn, "2026-12-01", rows)
    first = conn.execute("SELECT * FROM orders ORDER BY order_id").fetchall()

    load_day(conn, "2026-12-01", rows)
    second = conn.execute("SELECT * FROM orders ORDER BY order_id").fetchall()

    assert first == second
```

Here `conn` is a connection to a test database with an empty `orders` table.

## Where to start

Pick the job you would least like to rerun by hand, and ask what happens if it runs again right now. If you are not sure, write the test first.
