# berita — osu!ness news content

This repository is the Markdown content source for the Sunset `/news` pages.
Sunset reads individual `.md` files directly from the `news/` directory on the
`main` branch and refreshes the listing and article data about once a minute.
There is no folder-per-article or `index.md` convention.

## Add an article

Create a uniquely named Markdown file such as
`news/2026-12-18-winter-event.md`:

```markdown
---
title: Winter event begins
date: 2026-12-18
category: Events
tags: [event, winter]
banner: winter-event.jpg
preview: A short description shown on the news listing.
---

Write the full article in Markdown.

## Details

Use headings, links, lists, and emphasis as needed.
```

`title` and `date` are required. `category`, `tags`, `banner`, and `preview`
are optional. Tags use a single-line inline list. A banner may be an absolute
image URL or a filename under the repository's `banners/` directory; relative
filenames are resolved through GitHub's raw-content URL. Without a banner,
Sunset displays its fallback image.

The filename without `.md` becomes the article slug. Keep it unique and use
letters, numbers, underscores, or hyphens. Use an ISO `YYYY-MM-DD` date so
articles sort chronologically. After merging or pushing to `main`, the article
appears when the website's cached content refreshes; no website rebuild is
required.
