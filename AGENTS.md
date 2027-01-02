# PROJECT KNOWLEDGE BASE

**Generated:** 2026-03-20 **Commit:** 7f55776a **Branch:** main

## OVERVIEW

Composite GitHub Action that runs self-hosted Renovate in Docker with GitHub App auth. Runtime logic lives in `action.yaml` shell steps and `docker/entrypoint.sh`, not TypeScript.

## STRUCTURE

```text
./
├── action.yaml        # THE core runtime — config merging, Docker orchestration
├── docker/            # entrypoint.sh — tool installation (yq, node, bun, pnpm, yarn)
├── src/               # Scaffold TS — wait utility, not actual action logic
├── dist/              # Bundled output (committed, verified in CI)
├── docs/              # Astro/Starlight docs site (separate workspace package)
│   └── solutions/     # documented solutions to past problems, by category with YAML frontmatter (module, tags, problem_type)
├── .github/workflows/ # 9 workflows — CI, release, Renovate, security, bot agents
└── .github/           # Renovate config, path filters, CODEOWNERS, copilot-instructions
```

## WHERE TO LOOK

| Task | Location | Notes |
| --- | --- | --- |
| Action behavior | `action.yaml` | Config merging, Docker setup, cache, all inputs/outputs |
| Docker tool setup | `docker/entrypoint.sh` | Installs yq, Node.js, Bun, pnpm, Yarn; runs Renovate as ubuntu user |
| Config security | `action.yaml` → `validate_json()`, `merge_global_config()` | Protected fields: `allowedCommands`, `platform`, `gitAuthor`, `gitIgnoredAuthors`, `cacheDir`, `repositoryCache` |
| CI pipeline | `.github/workflows/main.yaml` | setup → check/test → build → build-docs → release |
| Release flow | `.github/workflows/main.yaml` → `release` job | Merges main→release branch, semantic-release, pushes major tag |
| Renovate self-config | `.github/renovate.json5` | Extends the `bfra-me/.github` internal preset and defines custom managers and post-upgrade tasks |
| Path filtering | `.github/filters.yaml` | Controls which CI jobs run based on changed paths |
| Docs site | `docs/` | Astro/Starlight — separate Bun workspace package |
| Agent instructions | `.github/copilot-instructions.md` | Golden rules for Copilot + Fro Bot collaboration |

## CODE MAP

| Symbol/File | Type | Role |
| --- | --- | --- |
| `action.yaml` | Composite Action | Entire action definition — inputs, config merge, Docker execution, caching |
| `docker/entrypoint.sh` | Shell Script | Docker container setup — tool installs, analytics, Renovate execution |
| `src/main.ts` | TS Entry | Scaffold — `@actions/core` wait utility (not used by composite action) |
| `src/wait.ts` | TS Module | Promise-based timer (scaffold) |
| `dist/index.js` | Bundle | tsup output of src/ — committed artifact |

## CONVENTIONS

- **Package manager**: Bun, pinned by `packageManager` in `package.json`. Never pnpm/npm/yarn for repo tooling. The pnpm and Yarn installed by `docker/entrypoint.sh` are downstream Renovate support, not repo tooling.
- **Node.js**: Node 24 remains the tooling runtime (Vitest, tsup, semantic-release).
- **Checks**: Biome lints, Prettier formats, and `tsc` type-checks. `lint-staged` checks only staged files.
- **Testing**: `bun run test` (Vitest). Never `bun test`, which runs Bun's own test runner.
- **ESM-only**: No `require()` or `module.exports`.
- **Action pins**: External workflow actions pinned to **full commit SHAs** with version comment.
- **Renovate annotations**: `# renovate: datasource=... depName=...` on version lines for auto-updates.
- **Commits**: Conventional commits (`feat`, `fix`, `build`, `chore`, etc.). Semantic commit types vary by update severity for Renovate deps.
- **Shell**: `bash -Eeuo pipefail` in all workflow and action shell steps.
- **Type safety**: Strict — no `any`, `@ts-ignore`, `@ts-expect-error`. `bun run check-types` runs `tsc` over `src/` and root `*.ts` (see `tsconfig.json`).
- **Hooks**: `simple-git-hooks` + `lint-staged` via `postinstall`. Set `SKIP_INSTALL_SIMPLE_GIT_HOOKS=1` when installing in a shared worktree so the install doesn't rewrite hooks. No `pre-push` hooks (interferes with Renovate automation).
- **Release**: `main` → merge to `release` branch → `semantic-release` → pushes the major version branch (`v<major>`).
- **Workspace**: Bun workspace — root + `docs/`.

## ANTI-PATTERNS (THIS PROJECT)

- **Never override protected config fields** — `allowedCommands`, `platform`, `gitAuthor`, `gitIgnoredAuthors`, `cacheDir`, `repositoryCache` are security boundaries in config merging.
- **Never use `pull_request_target`** unless explicitly justified in PR body.
- **Never pass untrusted user content into shell evaluation**.
- **Never add `pre-push` hooks** to agent automation workflows.
- **No dist drift** — if `src/` changes, rebuild `dist/` with `bun run build-action` and commit artifacts. CI verifies this.
- **No dependency sprawl** — minimize added packages.

## UNIQUE STYLES

- `zzglobal_config` env var in `action.yaml` — stores base Renovate config as inline JSON in the step's `env` block (the `zz` prefix is intentional naming).
- Docker entrypoint includes analytics/metrics collection via inline Node.js scripts (`record_docker_metric`, `record_failure`).
- Self-test step in CI uses `./` to test the action in its own workflow.
- Multi-agent collaboration: Copilot and Fro Bot have a documented handoff protocol in copilot-instructions.

## COMMANDS

```bash
bun run bootstrap               # Install deps (bun install)
bun install --frozen-lockfile   # CI install
bun run build                   # Action bundle + docs workspace build
bun run build-action            # Action bundle only (tsup)
bun run check                   # Type-check + lint + docs check
bun run test                    # Vitest (not `bun test`)
bun run dev                     # tsup watch mode
bun run fix                     # Biome lint fixes + Prettier write
bun run check-types             # tsc --noEmit
bun run lint                    # Biome lint + Prettier check
bun run --cwd docs <script>     # Docs workspace script, from root
```

## NOTES

- `src/` TypeScript is scaffold code (wait utility from GitHub Action template). The actual action logic is entirely in `action.yaml` shell steps and `docker/entrypoint.sh`.
- Renovate runs in Docker. `container` is the only supported `execution-mode`; other values warn and fall back to it.
- The `release` job uses a dedicated `release` branch — it merges `main` into `release`, runs semantic-release there, then pushes the major version branch.
- Cache key: `renovate-cache-v{MAJOR}` uses the Renovate major version, not the action version.
- The action wraps `renovatebot/github-action` — it doesn't run Renovate directly.
