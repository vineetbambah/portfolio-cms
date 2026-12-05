# portfolio-cms

Content for vineetbambah.com. The site reads this repo and refreshes within ~5 minutes of a push.

- `profile.json`: name, the "currently learning" line, email, social links. Photo = GitHub avatar of `githubUser`.
- `blogs/<slug>.md` or `.mdx`: one post each, shown under "Technical Writings" at `blog.vineetbambah.com/<slug>`.

Post frontmatter:

```yaml
---
title: Post title            # required
date: 2026-12-06             # required, newest first
description: One-line summary
youtubeId: abc123            # optional, the part after watch?v=
tags: [rust, wasm]
draft: true                  # optional, hides the post
---
```

- `.md` = plain markdown. `.mdx` = markdown plus `<YouTube id="..." start="42" />`.
- Images: put them in `blogs/images/` and write `![alt](images/pic.png)`.
