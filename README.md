# timloughrist.com

Static site built with [Hugo](https://gohugo.io/) (v0.170) and a small custom theme in `layouts/` + `assets/css/main.css`.

## Writing

- New post: `hugo new content posts/my-post-slug/index.md`, then put images next to `index.md` and reference them by filename.
- Preview: `hugo server`, then open http://localhost:1313
- Publish: commit and push to `main`. The server checks GitHub every few minutes, rebuilds, and publishes.

Post URLs keep the old WordPress format (`/YYYY/MM/DD/slug/`), so existing links still work.
