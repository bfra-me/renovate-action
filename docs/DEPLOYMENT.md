# Documentation Deployment

This document outlines GitHub Pages deployment for this documentation site.

## Build and deploy

1. Build docs using Astro/Starlight.
2. Upload artifacts from `docs/dist`.
3. Deploy artifacts to GitHub Pages.

## Local commands

Requires Node 24 and the Bun version pinned by `packageManager` in the root `package.json`. Run from the repository root:

```bash
bun run bootstrap
bun run --cwd docs build
```

## Notes

- This site no longer hosts analytics dashboards.
- See the [current Usage guide](src/content/docs/guides/usage.md) for v10 usage and Docker execution context.
