# 100percentblog

This is a static GitHub Pages site. Serve the repository root with a local HTTP server to preview it, for example `python3 -m http.server 8000`, then open `http://localhost:8000/`.

## Add a static page

Create a Markdown file in `pages/`, such as `sample.md`, and add its filename to the `pages` array in `pages/pages.json`. Page filenames may contain letters, numbers, underscores, and hyphens. Use front matter for the navigation title:

```markdown
---
title: Sample
---

Your page content goes here.
```

Pages appear in manifest order in the sidebar's Pages section, above Recent Posts. The YouTube link follows the static pages in that section. On narrow screens, the Menu button opens the sidebar; Escape closes it. Pages use links like `#page=sample` and the same Markdown formatting as posts. They do not appear in the recent posts list or post pagination. Add blog posts to `posts/posts.json` separately. The site is deployed by `.github/workflows/deploy-pages.yml` on pushes to `main`.
