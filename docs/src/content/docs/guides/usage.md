---
title: Usage
description: Current v11 guidance for running Renovate with GitHub App authentication.
---

## Workflow shape

Use the action from a scheduled or manually dispatched workflow. A push trigger on your default branch can also run Renovate after changes land. Avoid pull-request triggers: the action needs the GitHub App private key, even with `dry-run` enabled.

```yaml
name: Renovate

on:
  schedule:
    - cron: "0 */6 * * *"
  workflow_dispatch:

jobs:
  renovate:
    runs-on: ubuntu-latest
    steps:
      - uses: bfra-me/renovate-action@v11
        with:
          renovate-app-id: ${{ secrets.APPLICATION_ID }}
          renovate-app-private-key: ${{ secrets.APPLICATION_PRIVATE_KEY }}
```

The GitHub App ID and private key are required inputs. The action creates an installation token for the repository owner and passes it to Renovate. Install the App with access to the repositories that Renovate should manage.

The Renovate version is set by `RENOVATE_VERSION` in `action.yaml`. The action definition is the authority for that version and for the complete input and output contract.

## Supported optional inputs

| Input                 | Purpose                                                                  | Default     |
| --------------------- | ------------------------------------------------------------------------ | ----------- |
| `autodiscover`        | Discover repositories instead of running only on the current repository. | `false`     |
| `autodiscover-filter` | Filter repositories when autodiscovery is enabled.                       | `[]`        |
| `branch`              | Run Renovate against a specific base branch.                             | unset       |
| `cache`               | Enable the Renovate cache.                                               | `false`     |
| `dry-run`             | Run Renovate in `extract` dry-run mode. See [Dry runs](#dry-runs).       | `false`     |
| `execution-mode`      | Execution mode. Only `container` is supported.                           | `container` |
| `global-config`       | Add Renovate configuration as a JSON object.                             | `{}`        |
| `log-level`           | Set the Renovate log level.                                              | `info`      |
| `print-config`        | Log the fully resolved Renovate configuration.                           | `false`     |

For a full input description, see [`action.yaml`](https://github.com/bfra-me/renovate-action/blob/main/action.yaml).

## Dry runs

`dry-run: true` sets Renovate's dry-run mode to `extract`. By default, Renovate stops after extracting dependencies. If you set `branch` or configure `baseBranchPatterns`, Renovate can also look up updates. Neither path creates branches or pull requests. Do not rely on the log for a full preview of a normal run.

## GitHub App inputs

Pass the required credentials through encrypted GitHub Actions secrets:

```yaml
with:
  renovate-app-id: ${{ secrets.APPLICATION_ID }}
  renovate-app-private-key: ${{ secrets.APPLICATION_PRIVATE_KEY }}
```

Do not place the private key directly in workflow YAML or in `global-config`.

## Global configuration and protected fields

`global-config` must be valid JSON whose top-level value is an object. The action merges it with its base Renovate configuration. `onboardingConfig` is merged with the base onboarding configuration; other supplied top-level values are applied to the base configuration, with arrays replaced by the supplied arrays.

The following boundaries are enforced by the action and cannot be changed through `global-config`:

- `allowedCommands`
- `platform`
- `gitAuthor`
- `gitIgnoredAuthors`
- `cacheDir`
- `repositoryCache`
- `globalExtends` (ignored with a warning, because its presets load after the action filters the configuration)

The action also removes these fields from `force` and individual `repositories` entries. In those objects, it ignores overrides for dry runs, repository selection and base branches. Use the action inputs to control those settings.

Only trusted workflow authors should supply `global-config`. If you set `endpoint` or `RENOVATE_ENDPOINT`, use a trusted HTTPS URL for the GitHub API. Renovate sends the GitHub App installation token to that URL.

The action filters only the fields you supply directly; presets named in `extends` resolve later, inside Renovate, and are not filtered. A top-level `repositories` list is kept: explicit action filters still apply to autodiscovery, but Renovate may use the configured list when discovery finds no matches.

Invalid JSON or a non-object value causes the action to use the base configuration instead of the supplied value. See the merge and validation logic in [`action.yaml`](https://github.com/bfra-me/renovate-action/blob/main/action.yaml) for the authoritative behavior.

## Docker execution

Renovate runs in a Docker container, and `execution-mode` defaults to `container`. Other values are not supported and fall back to container mode with a warning.

The container setup and tool installation behavior is defined by [`docker/entrypoint.sh`](https://github.com/bfra-me/renovate-action/blob/main/docker/entrypoint.sh).
