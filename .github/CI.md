# platform-lsp CI

The CI for platform-lsp lives in [`folio-org/kitfox-github`](https://github.com/folio-org/kitfox-github). The workflows there are `.github/workflows/platform-*.yml`, and their actions are under `.github/actions/platform/`.

- [Platform CI Documentation Index](https://github.com/folio-org/kitfox-github/blob/master/.github/docs/platform/README.md) - snapshot flow, release flow, and one page per workflow
- [kitfox-github CI Overview](https://github.com/folio-org/kitfox-github/blob/master/.github/CI.md) - workflow list, triggers, and the secrets and variables the platform workflows need

## How the platform workflows run

| Workflows (kitfox-github) | Trigger | Runs in |
|---------------------------|---------|---------|
| `platform-release-update.yml` → `platform-release-update-flow.yml` | This repository's `release-scan.yml` (new component or application version, daily cron, manual dispatch), one call per configured branch | platform-lsp, with its `github.token` |
| `platform-release-pr-check.yml`, `platform-merge-queue-check.yml`, `platform-post-merge-flow.yml` | Webhook listener dispatch on platform-lsp pull request, check and merge group events | kitfox-github, with a Eureka CI App token scoped to platform-lsp |
| `platform-application-update.yml`, `platform-release-preparation.yml`, `platform-post-release-bump.yml`, `platform-toggle-app-workflow.yml` | Manual `workflow_dispatch` | kitfox-github |

Only the Kitfox team and organization admins can run workflows in kitfox-github. The manual workflows have no separate approval step.

## What stays in this repository

| File | Purpose |
|------|---------|
| [`workflows/release-scan.yml`](workflows/release-scan.yml) | Reads the branches from `update-config.yml` and calls kitfox-github `platform-release-update.yml` for each of them. Started by kitfox-github `platform-update-router.yml` when a Eureka component or an application has a new version, daily by cron, and manually (`dry_run` input) |
| [`workflows/release-package.yml`](workflows/release-package.yml) | Builds and uploads the platform release archive when a GitHub release is created. See [Release Package Flow](docs/release-package-flow.md) |
| [`actions/folio-release-creator`](actions/folio-release-creator/) | Collects application descriptors from FAR and platform files into the release archive |
| [`actions/slack-notification`](actions/slack-notification/) | Slack notification for `release-package.yml` |
| [`release-package-config.yml`](release-package-config.yml) | File list for the release archive |
| [`update-config.yml`](update-config.yml) | Branches the release scan updates, PR settings, rulesets and merge queue settings. Read from `master` by the kitfox-github platform workflows and by branch ruleset automation |
| [`templates/update-config.yml.template`](templates/update-config.yml.template) | Branch entry template. `platform-release-preparation.yml` reads it from `master` |

## release-scan.yml

The workflow sets `permissions: {}` at the top level. The `get-config` job reads `update-config.yml` with `contents: read`. The `update-branches` matrix job, `Update <branch>`, grants `contents: write` and `pull-requests: write` and calls `folio-org/kitfox-github/.github/workflows/platform-release-update.yml@master` for each configured branch. The matrix stays in this workflow, so the run page shows one group per branch. Commits are authored by `eureka-ci[bot]`, pull requests are opened by `github-actions[bot]`. This repository holds no Eureka CI App key.

Secrets passed explicitly by the caller:

| Secret | Purpose |
|--------|---------|
| `DOCKERHUB_USERNAME` | Docker Hub user for Eureka component version lookups |
| `DOCKERHUB_TOKEN` | Docker Hub token for Eureka component version lookups |
| `EUREKA_CI_SLACK_BOT_TOKEN` | Slack notifications for branch updates |
| `EUREKA_CI_REVIEWER_APP_CLIENT_ID`, `EUREKA_CI_REVIEWER_APP_KEY` | Reviewer GitHub App, requests the team reviewers on update pull requests |

Repository variables the chain reads in this repository's context:

| Variable | Purpose |
|----------|---------|
| `FAR_URL` | FAR base URL. Required; must be an `https` URL, otherwise input validation fails |
| `GENERAL_SLACK_NOTIF_CHANNEL` | General Slack channel for update notifications |

`release-package.yml` uses `GITHUB_TOKEN` and `EUREKA_CI_SLACK_BOT_TOKEN`.

The webhook-dispatched workflows in kitfox-github also read this repository's `SLACK_NOTIF_CHANNEL` variable through the API.

## Change history

See [CHANGELOG.md](CHANGELOG.md).
