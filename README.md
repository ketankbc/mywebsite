
My personal website.

## Publishing a blog post

Create one Markdown file per post in `_posts/`, using the filename format
`YYYY-MM-DD-post-title.md`. Start the file with a title and a short description,
then write the article below the second `---` line.

```markdown
---
title: "My post title"
description: "A short summary for the blog list."
---

Write the article here. Use `##` for section headings.
```

Commit the file to the branch that publishes the site. The GitHub Pages Jekyll
build turns it into a page and adds it to `/blog/`, newest first. The filename
sets the date and slug in the post URL. Store images under `assets/img/blog/`
and link to them from the article.
