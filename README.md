# Rob Tomlin's homepage

A Jekyll site using the GitHub Pages Minimal theme. GitHub Pages builds and
publishes the site from this repository.

## Run locally

Install Ruby and the GitHub Pages gems, then start Jekyll:

```sh
gem install github-pages webrick
jekyll serve
```

Open the local address printed by Jekyll.

## Add an update

Create a Markdown file in `_posts` named `YYYY-MM-DD-title.md`, with front
matter followed by the post content:

```markdown
---
title: My update
---

Write the update here.
```

Updates appear on the homepage automatically, newest first.
