# Starter Architecture

## Ownership

The public starter depends only on the canonical ISC engine at `geek-blog/blog-engine`. `vovka/blog-engine` is a
fallback mirror and must never appear in an official dependency or lock. The private enhancer is optional authoring
tooling, not a site runtime dependency.

## Bootstrap

`scripts/geek-blog.js` reads the exact public engine SHA from `geek-blog.lock.json`, caches that checkout per user,
and invokes the revision's workspace CLI. The engine hydrates the ignored `.yalc/blog-engine` package with exact
Yalc, verifies signatures and the tracked npm lock, and runs `npm ci`.

`npm run dev` performs setup, content processing, and server startup. `npm run build` follows the same path in
GitHub Actions. No workflow rewrites `package.json`, deletes the npm lock, or follows a branch.

## Instance Responsibilities

`blog.config.js` contains branding, author, base path, Giscus destination, and consent policy. Environment files or
GitHub environment variables provide canonical URL, robots profile, analytics hosts, and provider IDs.

Analytics and indexing are disabled by default. Processing derives `robots.txt` and `sitemap.xml` from resolved
configuration. The private enhancer installs under `.geek-blog/tools/enhancer` only after entitlement succeeds.

---
Last updated: 2026-07-23
