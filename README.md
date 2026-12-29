# Personal GitHub Pages Blog

The source for the Jekyll-based personal site hosted through GitHub Pages at [`black-code23.github.io`](https://black-code23.github.io/).

## Local Preview

```bash
bundle install
bundle exec jekyll serve
```

Then open `http://127.0.0.1:4000/`.

## Editing the Site

- `_config.yml` - site title, description, social settings, and Jekyll configuration
- `index.md` - home page
- `about.md` - about page
- `_posts/` - blog posts
- `_includes/` - reusable page components
- `assets/` and `images/` - static resources

## Writing a Post

Create a Markdown file in `_posts/` using `YYYY-MM-DD-title.md` and include Jekyll front matter:

```markdown
---
title: "Post title"
date: 2026-01-01
categories: [category]
---
```
