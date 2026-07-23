# Repository Guidance

This repository is the public Geek Blog GitHub Template.

- Keep `blog-engine` as `file:.yalc/blog-engine`; never use a Git URL or the fallback mirror.
- Pin exact canonical engine and enhancer commits in `geek-blog.lock.json`.
- Keep `package-lock.json` tracked and `.yalc/`, `yalc.lock`, and `.geek-blog/` ignored.
- Route local and CI commands through `scripts/geek-blog.js`.
- Keep the root runtime dependency limited to the public engine.
- Treat enhancement as optional and entitlement-gated; never expose `GEEK_BLOG_TOKEN`.
- Keep analytics and indexing disabled in examples until owners provide real environment-specific values.
- Store branding, author, base path, comments, and consent policy in `blog.config.js`.
- Do not copy environment parsing or provider IDs into `blog.config.js`.
