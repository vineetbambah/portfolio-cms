# portfolio-cms

Content for vineetbambah.com. The site reads this repo and picks up changes within ~5 minutes of a push.

## profile.json

| field | what it does |
|---|---|
| `name`, `tagline` | top of the homepage |
| `githubUser` | photo = this GitHub account's avatar |
| `learning`, `learningUpdated` | the live "currently learning" line; `learningUpdated` (YYYY-MM-DD) shows as "updated N days ago" |
| `email`, `socials` | icon row in the header; labels `GitHub`, `X`, `LinkedIn` get icons |
| `stickers` | draggable stickers. Illustrated: `{ "text": "label", "icon": "coffee" }` with icon `nitj`, `coffee`, `football` or `mtb`. Text pill: `{ "text": "...", "bg": "#hex", "fg": "#hex" }` (bg defaults to the site accent) |

## blogs/

One post per file: `blogs/<slug>.md` → `blog.vineetbambah.com/<slug>`.

Copy `blogs/template.md`, rename the copy to the URL slug you want, and edit its title, description, date, tags, and body. Remove `draft: true` (or set it to `false`) when the post is ready to publish. The original template stays hidden because it is a draft.

```yaml
---
title: Post title            # required
date: 2026-12-06             # required, newest first
description: One-line summary shown under the title on the homepage
tags: [rust, wasm]
type: note                   # optional: short TIL, listed under "Notes" instead of "Technical Writings"
citation: true               # optional: adds a "Cite this post" BibTeX block
draft: true                  # optional: hides the post
---
```

- Posts use plain Markdown. Footnotes (`[^1]`), tables and task lists work.
- 3 or more `##`/`###` headings → automatic table of contents.
- Images: put them in `blogs/images/`, write `![alt](images/pic.png "Caption")`.

## Diagram style

Use one style everywhere so post diagrams are recognisably yours:
draw diagrams in [Excalidraw](https://excalidraw.com) with the hand-drawn font, ink `#1c1917` strokes,
and the site accent green `#1f7a4d` for the one thing the reader should look at. Export as SVG with a
transparent background into `blogs/images/`, so it works in light and dark mode.
