# Renovate Action documentation

This directory contains the Astro/Starlight documentation site for the current v10 GitHub Action. The active user entrypoint is the [Usage guide](src/content/docs/guides/usage.md). Runtime behavior remains authoritative in [`action.yaml`](../action.yaml) and [`docker/entrypoint.sh`](../docker/entrypoint.sh); the docs explain how to use that behavior and should not replace those files as specifications.

## Workspace structure

```text
docs/
├── src/content/docs/    # Markdown and MDX routes
├── public/              # Static site assets
├── astro.config.mjs     # Site and sidebar configuration
├── package.json         # Docs workspace commands
└── DEPLOYMENT.md        # GitHub Pages deployment handoff
```

Files under `src/content/docs/` become routes based on their paths. The `guides/` directory contains maintained user guidance. The `legacy/` directory contains retained historical material and is not current runtime authority.

## Local workflow

Use Node 24 and the Bun version pinned by `packageManager` in the root `package.json`. Run these commands from the repository root:

| Command                      | Purpose                                      |
| ---------------------------- | -------------------------------------------- |
| `bun run bootstrap`          | Install all workspace dependencies.          |
| `bun run --cwd docs dev`     | Start the local Astro development server.    |
| `bun run --cwd docs check`   | Run Astro/Starlight content and type checks. |
| `bun run --cwd docs build`   | Build the production site into `docs/dist`.  |
| `bun run --cwd docs preview` | Preview the production build locally.        |

`bun run check-docs` also runs the docs check, and `bun run check` includes it. Use `bun run build` when validating the complete repository build.

## Deployment handoff

The production site is deployed to GitHub Pages from the built `docs/dist` artifacts. See [`DEPLOYMENT.md`](DEPLOYMENT.md) for the deployment steps. Content changes should remain limited to documentation files; runtime, workflow, and deployment-policy changes are outside this workspace README's scope.
