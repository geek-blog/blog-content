# Starter Workspace

## Overview

The starter is a safely disabled public blog that becomes runnable from a fresh clone with `npm run dev`.

## Key Files And Structure

- `scripts/geek-blog.js`: dependency-free exact-engine launcher.
- `geek-blog.lock.json`: canonical engine and optional enhancer repositories, SHAs, packages, and commands.
- `package.json`: stable `file:.yalc/blog-engine` dependency and workspace-backed scripts.
- `package-lock.json`: reviewed npm resolution for the pinned Yalc package.
- `blog.config.js`: instance-owned branding, comments, and consent policy.
- `examples/environments/`: separate local, test, and production examples.
- `.github/workflows/deploy.yml`: the same `npm run build` path used locally.
- `.github/workflows/enhance.yml`: optional customer-token enhancement example.

## How It Works

The launcher validates Node 20, lock schema, canonical repository, exact SHA, and command availability before
fetching the public engine. The engine owns source caching, project-isolated Yalc, signature checks, npm locks,
content processing, build, preview, doctor, and explicit update behavior.

Analytics and indexing remain disabled until explicit environment values pass production validation. Processing
writes `robots.txt` every time and writes `sitemap.xml` when `VITE_SITE_URL` exists.

Comments remain disabled until Giscus repository and category IDs are configured and a post sets `comments: true`.
The stable `commentId` prevents discussion mapping from changing when a slug changes.

## Testing Strategy

Run `npm run build` in Node 20. A clean-clone contract also removes all ignored state before the run. Run
`npm run doctor` after setup. Entitlement tests use `npm run enhance -- --dry-run` with and without private access.

## Important Patterns And Pitfalls

- Do not run `npm install` before the launcher hydrates `.yalc/blog-engine`.
- Do not hand-edit Yalc signatures or npm-lock package versions.
- Do not put the private enhancer in root dependencies.
- Do not enable indexing with an example canonical URL.

---
Last updated: 2026-07-23
