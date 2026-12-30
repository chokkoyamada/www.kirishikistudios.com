# Project Notes

Jekyll blog deployed to GitHub Pages (default branch: `gh-pages`).

## Environment

- Ruby version managed by [mise](https://mise.jdx.dev/) — see `mise.toml` (`ruby = "3.4"`, currently 3.4.13)
- `.ruby-version` should match the resolved mise version
- Ruby is capped at 3.4.x: the `github-pages` gem pins `jekyll = 3.10.0` → `jekyll-commonmark` → `commonmarker ~> 0.22`, which requires Ruby < 4.0. Do not bump Ruby to 4.x.

## Setup

```bash
mise install        # install Ruby from mise.toml
bundle install      # install gems (Gemfile.lock is gitignored)
```

## Commands

```bash
bundle exec jekyll serve        # local preview at http://localhost:4000
bundle exec jekyll compose      # create a new post (jekyll-compose)
bundle exec jekyll build        # build to _site/
```

Note: `_site/` contains some tracked files despite being gitignored — avoid committing regenerated build output.
