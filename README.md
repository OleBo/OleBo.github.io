# Olaf Bochmann — Portfolio & Journal

Personal website featuring selected research and software projects, background, teaching, and journal posts.

[![Live site](https://img.shields.io/website?url=https%3A%2F%2Folebo.github.io&label=live%20site)](https://olebo.github.io/)
![Built with Jekyll](https://img.shields.io/badge/built%20with-Jekyll-CC0000?logo=jekyll&logoColor=white)
![Markdown](https://img.shields.io/badge/content-Markdown-000000?logo=markdown&logoColor=white)
[![Last commit](https://img.shields.io/github/last-commit/OleBo/OleBo.github.io?label=last%20commit)](https://github.com/OleBo/OleBo.github.io/commits/master/)

## What’s here

- **Selected work:** research, scientific computing, machine learning, and educational software.
- **Journal:** project notes, technical explorations, and book and prototype announcements.
- **About and CV:** research background, teaching, and contact information.
- **Teaching:** links to interactive data science textbooks.

Visit the published site at **[olebo.github.io](https://olebo.github.io/)**.

## Technology

- [Jekyll](https://jekyllrb.com/) generates the static site from Markdown, Liquid templates, and HTML.
- [Kramdown](https://kramdown.gettalong.org/) parses Markdown content.
- `jekyll-sitemap` generates the sitemap; `jekyll-gist` supports embedded GitHub Gists in posts.
- GitHub Pages publishes the `master` branch from the repository root.
- The Ruby dependencies are declared in [`Gemfile`](Gemfile) and pinned in [`Gemfile.lock`](Gemfile.lock).

## Run locally

Install a Ruby version compatible with the Jekyll dependencies and [Bundler](https://bundler.io/), then run:

```sh
bundle install
bundle exec jekyll serve
```

Open [http://localhost:4000](http://localhost:4000) to preview the site. To build the static output without starting the development server:

```sh
bundle exec jekyll build
```

The generated site is written to `_site/`.

## Add a journal post

Create a Markdown file in `_posts/` named with the post date, for example `2026-12-05-my-project.md`, and add Jekyll front matter:

```yaml
---
layout: post_notes
title: "My project"
date: 2026-12-05
---
```

Posts are listed automatically in the journal and on the homepage. The permalink format is `/blog/:year/:month/:day/:title`.

## Repository layout

```text
_includes/  Shared template fragments
_layouts/   Page and post layouts
_posts/     Journal entries
about/      About page
blog/       Journal index and Atom feed
css/        Site styles
cv/         Curriculum vitae
teaching/   Teaching resources
assets/     Images and other static assets
```
