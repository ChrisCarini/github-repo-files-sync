# 📄 GitHub Repo Files Sync

For Common GitHub files across my repositories.

This repository contains common configuration files/GitHub Action workflows I use across my repositories.

Using the [action-github-file-sync](https://github.com/BetaHuhn/action-github-file-sync) Action the files/workflows are automatically kept in sync. It runs on every push and creates a PR in my other repositories if a file was changed.

## Workflow action pins

Pin remote `uses:` references in `.github/workflows/` and the distributed `github/workflows/` templates to a full commit SHA with a version comment (`owner/action@<sha> # vX.Y.Z`). Mixing a floating major tag with a SHA pin for the same action can hide patch updates from Dependabot.

The **Check action pins** PR check enforces this with [pinact](https://github.com/suzuki-shunsuke/pinact). Run `pinact run --fix=false --no-api` locally. Intentional `@main` exceptions are listed in [`.pinact.yaml`](.pinact.yaml).

## `GH_PAT` for `BetaHuhn/repo-file-sync-action`

Below are the permissions needed for the `BetaHuhn/repo-file-sync-action`:

| Permission | Reason                                                                                                                                                                           |
|:----------:|:---------------------------------------------------------------------------------------------------------------------------------------------------------------------------------|
|   `repo`   | Required to create/modify PRs (see [BetaHuhn/repo-file-sync-action#31](https://github.com/BetaHuhn/repo-file-sync-action/discussions/31#discussioncomment-674804) for details).  |
| `workflow` | Required to create or update workflow files.                                                                                                                                     |