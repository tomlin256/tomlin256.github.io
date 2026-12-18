# Rob Tomlin's homepage

A Jekyll site using the GitHub Pages Hacker theme. The `home` layout uses
Hacker's styles without adding a theme header to `index.md`.
The Pages workflow builds
and publishes the site on pushes to `main`. Set **Settings → Pages → Build and
deployment → Source** to **GitHub Actions** to use this workflow instead of
the built-in branch build.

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
