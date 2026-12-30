# Gopal's Blog

A simple Jekyll blog. It runs for free on GitHub Pages or Cloudflare Pages.

- Change the title, description and address in `_config.yml`.
- Edit the About page in `about.md`.
- Add posts as Markdown files in `_posts`, named `YYYY-MM-DD-title.md`.

## Preview on your computer

You need Ruby 3 with [Bundler](https://bundler.io). In this folder, run:

```sh
bundle install
bundle exec jekyll serve
```

Then open <http://localhost:4000/blog/>. The page rebuilds when you save a file, so refresh to see changes. Restart the command after changing `_config.yml`, and press Ctrl+C to stop.

The `Gemfile` uses the same versions as GitHub Pages. If the `github-pages` number on [GitHub's versions page](https://pages.github.com/versions.json) changes, put the new number in the `Gemfile` and run `bundle update`.
