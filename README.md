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

One post per file: `blogs/<slug>.md` or `.mdx` → `blog.vineetbambah.com/<slug>`.

```yaml
---
title: Post title            # required
date: 2026-12-06             # required, newest first
description: One-line summary shown under the title on the homepage
youtubeId: abc123            # optional, the part after watch?v=
tags: [rust, wasm]
type: note                   # optional: short TIL, listed under "Notes" instead of "Technical Writings"
citation: true               # optional: adds a "Cite this post" BibTeX block
draft: true                  # optional: hides the post
---
```

- `.md` = plain markdown. `.mdx` = markdown plus `<YouTube id="..." start="42" />`.
- Footnotes (`[^1]`), tables and task lists work in both.
- 3 or more `##`/`###` headings → automatic table of contents.
- Images: put them in `blogs/images/`, write `![alt](images/pic.png "Caption")`.

## Diagram style

Use one style everywhere so posts and video thumbnails are recognisably yours:
draw diagrams in [Excalidraw](https://excalidraw.com) with the hand-drawn font, ink `#1c1917` strokes,
and the site accent green `#1f7a4d` for the one thing the reader should look at. Export as SVG with a
transparent background into `blogs/images/`, so it works in light and dark mode.
