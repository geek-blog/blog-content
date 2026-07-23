# Geek Blog Content Starter

A public, runnable GitHub Template for a Markdown blog powered by the canonical
[`geek-blog/blog-engine`](https://github.com/geek-blog/blog-engine).

## Quick Start

Install Node 20 and Git, create a repository from this template, then run:

```sh
npm run dev
```

That single command fetches the exact engine commit in `geek-blog.lock.json`, hydrates
`file:.yalc/blog-engine`, runs `npm ci`, processes Markdown, and starts the development server.

No commercial access is required. Optional enhancement is separate:

```sh
gh auth login
npm run enhance -- --specific-file content/posts/my-post.draft.md --dry-run
```

Enhancement works only for GitHub users who can read the private enhancer repository. Customer-owned CI uses a
fine-grained read token stored as `GEEK_BLOG_TOKEN`.

## Commands

- `npm run dev` — idempotent setup, content processing, and development server
- `npm run build` — the same setup and processing path used in GitHub Actions
- `npm run process` — regenerate content modules, robots policy, and sitemap
- `npm run preview` — preview `dist/`
- `npm run doctor` — verify tools, pins, Yalc signatures, state, and npm lock
- `npm run enhance -- <args>` — run the entitled private enhancer
- `npm run workspace -- update --engine <sha>` — explicitly update the canonical engine pin and npm lock

## Safe Configuration

`blog.config.js` owns branding, author, base path, comments, and consent policy. Copy one of
`examples/environments/*.env.example` to a local environment file or set the values in a GitHub environment.

Analytics and indexing are disabled by default. Before enabling production indexing or analytics:

1. replace example domains and provider IDs;
2. complete `content/pages/privacy.md`;
3. configure a separate production GA4 property and Clarity project;
4. set `VITE_ROBOTS_INDEX=true` only after canonical metadata and Search Console are ready.

The engine recognizes both current analytics names and the legacy `VITE_GA4_MEASUREMENT_ID` and
`VITE_CLARITY_PROJECT_ID` aliases.

## Content Examples

Post frontmatter supports title, date, author, category, excerpt, tags, layout, cover image, and comments:

```yaml
---
title: "A useful post"
date: "2026-07-23"
author: "Your Name"
category: "Engineering"
excerpt: "What readers will learn."
tags: ["architecture", "ai"]
comments: true
commentId: "useful-post-v1"
---
```

The engine emits consent-aware SPA page views plus `article_scroll`, `article_read`, `outbound_click`, and
`dialogue_toggle` custom events. Provider failures are isolated.

## Reproducibility

Keep `package-lock.json` and `geek-blog.lock.json` tracked. Keep `.yalc/`, `yalc.lock`, and `.geek-blog/` ignored.
Official dependencies must never use the fallback `vovka/blog-engine` mirror or a moving branch.

See [docs/architecture.md](docs/architecture.md) and
[docs/features/starter-workspace.md](docs/features/starter-workspace.md).

## License

Starter content is MIT-licensed. The public engine is ISC-licensed. The optional enhancer is proprietary and
subject to a separate commercial license.
