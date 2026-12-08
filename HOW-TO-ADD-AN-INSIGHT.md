# How to publish an Insight

Everything happens in this GitHub repository. No coding is needed.

## 1. Make sure every writer is in `authors.json`

Each writer has a short id (lowercase, hyphens, no spaces) and their details:

```json
"jane-smith": {
  "name": "Jane Smith",
  "role": "Senior SAP GRC Consultant",
  "bio": "Jane leads Access Control implementations for financial services clients.",
  "linkedin": "https://www.linkedin.com/in/...",
  "photo": "images/jane-smith.jpg"
}
```

`role`, `bio`, `linkedin` and `photo` are optional. Without a photo, the site shows the person's initials.
To use a photo, upload it to an `images` folder and put its path in `photo`.

## 2. Add the post file

In the `posts` folder, click **Add file → Create new file**, name it something like
`sod-risks-in-s4hana.md` (the name becomes the post's web address), and start it with:

```
---
title: Five SoD risks that surface after an S/4HANA migration
date: 2027-01-15
authors: [ruchika-kapur, jane-smith]
tags: [Access Control, S/4HANA]
summary: One or two sentences shown on the Insights page.
---

Your article starts here.
```

List as many writers in `authors` as you like, separated by commas.
Add `draft: true` to the top section to hide a post until it's ready.

## 3. List it in `posts/posts.json`

Add the file name to the list (keep the quotes and commas):

```json
[
  "sod-risks-in-s4hana.md",
  "sample-first-insight.md"
]
```

Commit the changes. The post appears on the site after the next deploy, usually within a minute or two.
Posts are shown newest first, by their `date`.
