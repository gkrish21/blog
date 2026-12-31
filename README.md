# Gopal's Blog

A simple Jekyll blog. It runs for free on GitHub Pages or Cloudflare Pages.

- Change the title, description and address in `_config.yml`.
- Edit the About page in `about.md`.

## How to add a post

1. Make a new file in `_posts`, named with the date and a short title, such as `2027-01-05-my-next-post.md`.
2. Start it with these lines, and change the title and tags:

   ```yaml
   ---
   layout: post
   title: "My next post"
   tags: [learning]
   ---
   ```

3. Write the post below them in [Markdown](https://www.markdownguide.org/basic-syntax/).

Once the site is online, saving the file to the `main` branch publishes the post a minute or so later. A post dated in the future may stay hidden until the site is next built after that date.

## Preview on your computer

You need Ruby 3 with [Bundler](https://bundler.io). In this folder, run:

```sh
bundle install
bundle exec jekyll serve
```

Then open <http://localhost:4000/blog/>. The page rebuilds when you save a file, so refresh to see changes. Restart the command after changing `_config.yml`, and press Ctrl+C to stop.

The `Gemfile` uses the same versions as GitHub Pages. If the `github-pages` number on [GitHub's versions page](https://pages.github.com/versions.json) changes, put the new number in the `Gemfile` and run `bundle update`.
