# GitHub Actions and Workflows

[![License](https://img.shields.io/github/license/bruzit/github-actions-and-workflows)](LICENSE)
[![Last commit](https://img.shields.io/github/last-commit/bruzit/github-actions-and-workflows)](https://github.com/bruzit/github-actions-and-workflows/commits)
[![MegaLinter](https://github.com/bruzit/github-actions-and-workflows/actions/workflows/megalinter-pull-request.yaml/badge.svg)](https://github.com/bruzit/github-actions-and-workflows/actions/workflows/megalinter-pull-request.yaml)
[![Semantic Release](https://github.com/bruzit/github-actions-and-workflows/actions/workflows/semantic-release.yaml/badge.svg)](https://github.com/bruzit/github-actions-and-workflows/actions/workflows/semantic-release.yaml)

Reusable GitHub Actions and Workflows forming the CI baseline for every BruzIT repository: semantic-release versioning, MegaLinter linting and Renovate dependency updates.

Maturity: `v0`, best-effort support.

## Contents

<!-- START doctoc generated TOC please keep comment here to allow auto update -->
<!-- DON'T EDIT THIS SECTION, INSTEAD RE-RUN doctoc TO UPDATE -->

- [Features](#features)
- [Installation and Setup](#installation-and-setup)
- [Usage](#usage)
  - [Use Semantic Release Action](#use-semantic-release-action)
  - [Use MegaLinter Workflow](#use-megalinter-workflow)
  - [Use Renovate Workflow](#use-renovate-workflow)
  - [Handle Secret Scan Findings](#handle-secret-scan-findings)
  - [Add Table of Contents](#add-table-of-contents)
- [Support](#support)
- [Development](#development)
  - [Linting](#linting)
- [Contributing](#contributing)
- [License and Copyright](#license-and-copyright)
- [Stats](#stats)

<!-- END doctoc generated TOC please keep comment here to allow auto update -->

## Features

- Semantic Release: [`semantic-release/action.yaml`](semantic-release/action.yaml) composite action with the Conventional Commits preset. It tags SemVer versions, from `v0.0.0` on the root commit of an untagged repository (GitHub rejects that push and the one of `v0` when a workflow changed since the first commit; then tag the first commit `v0.0.0` and `v0` by hand, as the error says), moves the major tag (`v0`), and publishes [GitHub releases](../../releases) and [`CHANGELOG.md`](CHANGELOG.md), all pushed as a GitHub App.
- MegaLinter: reusable [`.github/workflows/megalinter.yaml`](.github/workflows/megalinter.yaml) workflow with the `terraform` flavor. It checks that commit subjects follow Conventional Commits, commits fixes back to same-repository pull requests and runs a gitleaks secret scan ([gitleaks/gitleaks GitHub repository](https://github.com/gitleaks/gitleaks)) of the pull request's commits, or of the full history of all branches outside pull requests, in its own job `Secret scan`, and checks a generated README table of contents in its job `Table of contents`. It uses MegaLinter's default rules, except [`.markdownlint.yaml`](.markdownlint.yaml) (no line length) and [`zizmor.yaml`](zizmor.yaml) (tag-pinned actions allowed).
- Renovate: reusable [`.github/workflows/renovate.yaml`](.github/workflows/renovate.yaml) workflow. It runs self-hosted Renovate ([renovatebot/github-action GitHub repository](https://github.com/renovatebot/github-action)) as a GitHub App on every repository of the calling organization.

## Installation and Setup

Nothing to install: callers reference the action and the workflows at `@v0`. Each needs a GitHub App, an environment and a caller workflow; see Usage.

## Usage

The callers below are the ones in [bruzit/.github workflows](https://github.com/bruzit/.github/tree/main/.github/workflows).

### Use Semantic Release Action

Create `.github/workflows/semantic-release.yaml`:

```yaml
---
name: Semantic Release

on:
  push:
    branches:
      - main

concurrency:
  group: ${{ github.workflow }}

jobs:
  release:
    name: Release
    environment: release
    runs-on: ubuntu-slim
    permissions: {}
    steps:
      - name: Semantic Release
        uses: bruzit/github-actions-and-workflows/semantic-release@v0
        with:
          client-id: ${{ vars.GH_SEM_REL_APP_CLIENT_ID }}
          app-private-key: ${{ secrets.GH_SEM_REL_APP_PEM_FILE }}
```

To install additional semantic-release plugins, list them space-separated in the optional `plugins` input, e.g. `"@semantic-release/exec"`.

The job needs no `GITHUB_TOKEN` permissions: the action creates an installation token for the calling repository with `contents`, `issues` and `pull-requests` write and uses it for the checkout, the changelog commit, tag pushes, the GitHub release and release comments. There's no `GITHUB_TOKEN` fallback: `client-id` and `app-private-key` are required. A local `uses: ./semantic-release` needs a prior `actions/checkout` with `persist-credentials: false`.

[BruzIT GitHub Organization as Code](https://github.com/bruzit/github-organization-as-code) provisions the `release` environment, its `GH_SEM_REL_APP_CLIENT_ID` variable and `GH_SEM_REL_APP_PEM_FILE` secret from [`bruzit.yaml` of bruzit/.github](https://github.com/bruzit/.github/blob/main/bruzit.yaml); don't create them by hand or as repository variables or secrets. The organization environment is added to every repository and deployable from the default branch only; the App bypasses the default-branch ruleset to push the changelog commit:

```yaml
---
organization:
  environments:
    release:
      deployment_branches:
        - ~DEFAULT_BRANCH
      variables:
        GH_SEM_REL_APP_CLIENT_ID: "Iv1.0123456789abcdef"
      secrets:
        - GH_SEM_REL_APP_PEM_FILE
  rulesets:
    default-branch:
      bypass_apps:
        - 123456
```

BruzIT GitHub Organization as Code creates the secret with a placeholder value only; set the App's private key once per repository:

```shell
gh secret set GH_SEM_REL_APP_PEM_FILE --env release --repo OWNER/REPOSITORY < private-key.pem
```

Create the GitHub App per [GitHub Docs: Registering a GitHub App](https://docs.github.com/en/apps/creating-github-apps/registering-a-github-app/registering-a-github-app): webhook off; repository permissions Contents, Issues and Pull requests: Read and write; generate a private key; install it on the organization.

Configure semantic-release in the repository, for example like this repository's [`.releaserc.yaml`](.releaserc.yaml).

### Use MegaLinter Workflow

Create `.github/workflows/megalinter.yaml`:

```yaml
---
name: MegaLinter

on:
  pull_request:

jobs:
  megalinter:
    name: MegaLinter
    uses: bruzit/github-actions-and-workflows/.github/workflows/megalinter.yaml@v0
    permissions:
      contents: read
      pull-requests: write
    secrets:
      GH_AUTOFIX_APP_PEM_FILE: ${{ secrets.GH_AUTOFIX_APP_PEM_FILE }}

  required:
    name: Required (MegaLinter)
    needs: [megalinter]
    if: always()
    runs-on: ubuntu-slim
    permissions: {}
    steps:
      - if: contains(needs.*.result, 'failure') || contains(needs.*.result, 'cancelled')
        run: exit 1
```

Require only `Required (MegaLinter)` in the ruleset.

The caller grants `contents: read` for the checkout and `pull-requests: write` for MegaLinter's pull request comments, both with `GITHUB_TOKEN`; a called workflow's `GITHUB_TOKEN` cannot exceed the caller's permissions. Linters never get the App token.

The workflow pushes fixes as a GitHub App: commits pushed with `GITHUB_TOKEN` trigger no workflows and would leave the pull request head without the required checks. Only after MegaLinter succeeds with applied fixes on a pull request from the same repository, the workflow creates an installation token for the calling repository with `contents: write`, commits `style: apply megalinter fixes` as the App and pushes it to the pull request branch; the push re-runs the checks. The job uses the `autofix` environment without creating deployments; BruzIT GitHub Organization as Code provisions its `GH_AUTOFIX_APP_CLIENT_ID` variable and `GH_AUTOFIX_APP_PEM_FILE` secret like the `release` environment above. Pass the secret explicitly from the caller: a called workflow reads an environment secret only under a name its caller passes, and `secrets: inherit` fails zizmor. This App needs only Contents: Read and write and no ruleset bypass. Pull requests from forks and Dependabot get no secrets, so MegaLinter only reports their findings.

Create `.mega-linter.yaml` listing the linters for the repository, for example:

```yaml
---
ENABLE:
  - ACTION
  - MARKDOWN
  - YAML
```

Add `ANSIBLE`, `BASH` or `TERRAFORM` to `ENABLE` as needed; ansible-lint additionally requires an `.ansible-lint` file. Repositories with dependency lock files add `REPOSITORY_GRYPE` to `ENABLE_LINTERS`: Grype ([anchore/grype GitHub repository](https://github.com/anchore/grype)) scans the whole repository, fails on critical vulnerabilities and reports the rest; ignore a single finding with a `reason` in a `.grype.yaml` in the repository root. Copy [`.markdownlint.yaml`](.markdownlint.yaml) and [`zizmor.yaml`](zizmor.yaml) into the repository root and add `megalinter-reports/` to `.gitignore`.

Pull requests lint only changed files. To also lint the whole repository weekly, for example to catch newly published advisories for pinned action tags, create `.github/workflows/megalinter-scheduled.yaml`:

```yaml
---
name: MegaLinter Scheduled

on:
  schedule:
    - cron: "43 6 * * 1"
  workflow_dispatch:

jobs:
  megalinter:
    name: MegaLinter
    uses: bruzit/github-actions-and-workflows/.github/workflows/megalinter.yaml@v0
    permissions:
      contents: read
      pull-requests: write
    with:
      validate_all_codebase: true
```

Outside pull requests, the workflow commits no fixes; findings and applied fixes fail the run.

### Use Renovate Workflow

Create `.github/workflows/renovate.yaml` in the organization's `.github` repository:

```yaml
---
name: Renovate

on:
  schedule:
    - cron: "17 * * * *"
  workflow_dispatch:

jobs:
  renovate:
    name: Renovate
    uses: bruzit/github-actions-and-workflows/.github/workflows/renovate.yaml@v0
    permissions: {}
    secrets:
      GH_RENOVATE_APP_PEM_FILE: ${{ secrets.GH_RENOVATE_APP_PEM_FILE }}
```

The workflow creates an installation token for the whole organization and runs Renovate with `autodiscover` on every repository the App is installed on; `GITHUB_TOKEN` is unused. The job uses the `renovate` environment without creating deployments; its `GH_RENOVATE_APP_CLIENT_ID` variable and `GH_RENOVATE_APP_PEM_FILE` secret exist in the `.github` repository only. Runs of one organization are serialized.

Create the GitHub App per [Renovate Docs: GitHub](https://docs.renovatebot.com/modules/platform/github/): webhook off; repository permissions Administration, Dependabot alerts and Metadata: Read, Checks, Commit statuses, Contents, Issues, Pull requests and Workflows: Read and write; organization permission Members: Read; generate a private key; install it on all repositories of the organization.

Repositories without a Renovate configuration get an onboarding pull request, which extends the organization preset `renovate-config.json` of the `.github` repository when present ([Renovate Docs: Shareable Config Presets](https://docs.renovatebot.com/config-presets/)).

### Handle Secret Scan Findings

A failed `Secret scan` job has one of two annotations: `Secret found`, or `Secret scan broken` when the scan did not finish. The log names no file or commit, because any signed-in GitHub user can read the logs of a public repository.

On `Secret found`:

1. Find the secret: in a fresh clone of the repository, run the `docker run` command that the job log prints (needs Docker). It shows file, line and commit, not the value. For a pull request from a fork, run `gh pr checkout NUMBER` first. If nothing is found, the branch was rewritten or deleted after the scan; the secret is still exposed: `git fetch origin COMMIT && git checkout FETCH_HEAD` with the pull request's head commit, then run the command again.
2. Revoke it at its issuer, create a new one and replace it where it is used, within 24 hours. Removing it from the code or the history is not enough. Check the issuer's logs for misuse ([GitHub Docs: Remediating a leaked secret in your repository](https://docs.github.com/en/code-security/tutorials/remediate-leaked-secrets/remediating-a-leaked-secret)).
3. Only then add the `Fingerprint` from step 1 as a line to `.gitleaksignore` in the repository root. Until then the weekly run fails again each week. For a false positive, do only this step. In a pull request, leave out the commit at the start of the fingerprint (`file:rule:line`), because the rebase merge changes it.

GitHub e-mails a failed scheduled run only to the user who last changed its `cron` line or re-enabled the workflow, otherwise to its creator. In a repository that an App created from a template, that is the App: disable and enable the workflow once as the user who should get the e-mails.

### Add Table of Contents

GitHub shows an outline of every README. A long README that is also read outside GitHub can carry a generated table of contents in a `## Contents` section before `## Features`:

```markdown
## Contents

<!-- START doctoc -->
<!-- END doctoc -->
```

Generate it with doctoc ([thlorenz/doctoc GitHub repository](https://github.com/thlorenz/doctoc)), which needs Node.js, and commit the result:

```shell
npx --yes doctoc@2.5.0 --update-only README.md
```

The MegaLinter workflow's job `Table of contents` runs the same doctoc version with `--dryrun` on the root `README.md` and fails when the table differs from the headings below it; it commits nothing. A README without the doctoc block is not checked.

## Support

[Open a GitHub issue](../../issues). I answer best effort, as a community project.

## Development

### Linting

This repository lints itself with its own [`.github/workflows/megalinter.yaml`](.github/workflows/megalinter.yaml) workflow. To run it locally (needs Docker):

```bash
# report issues
docker run --rm -v "$PWD":/tmp/lint oxsecurity/megalinter-terraform:v10

# auto-fix where possible
docker run --rm -e APPLY_FIXES=all -v "$PWD":/tmp/lint oxsecurity/megalinter-terraform:v10
```

## Contributing

Open a pull request to `main`. Write commits per the [Conventional Commits 1.0.0 specification](https://www.conventionalcommits.org/en/v1.0.0/); semantic-release sets the version and changelog from them.

## License and Copyright

MIT License: [`LICENSE`](LICENSE)  
Copyright © 2026 Martin Bružina

## Stats

| Metric           | Badges                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                 |
|------------------|------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------|
| Commits          | [![Commits total](https://img.shields.io/github/commit-activity/t/bruzit/github-actions-and-workflows?label=commits%20total)](https://github.com/bruzit/github-actions-and-workflows/commits/main)                                                                                                                                                                                                                                                                                                                     |
| Issues           | [![Issues open](https://img.shields.io/github/issues/bruzit/github-actions-and-workflows?label=issues)](https://github.com/bruzit/github-actions-and-workflows/issues) [![Issues total](https://img.shields.io/github/issues-search?query=repo%3Abruzit%2Fgithub-actions-and-workflows%20is%3Aissue&label=issues%20total)](https://github.com/bruzit/github-actions-and-workflows/issues?q=is%3Aissue)                                                                                                                 |
| Pull requests    | [![Pull requests open, not draft](https://img.shields.io/github/issues-search?query=repo%3Abruzit%2Fgithub-actions-and-workflows%20is%3Apr%20is%3Aopen%20draft%3Afalse&label=PRs%20open)](https://github.com/bruzit/github-actions-and-workflows/pulls?q=is%3Apr+is%3Aopen+draft%3Afalse) [![Pull requests total](https://img.shields.io/github/issues-search?query=repo%3Abruzit%2Fgithub-actions-and-workflows%20is%3Apr&label=PRs%20total)](https://github.com/bruzit/github-actions-and-workflows/pulls?q=is%3Apr) |
| Checks on `main` | [![Checks on main](https://img.shields.io/github/check-runs/bruzit/github-actions-and-workflows/main?label=checks%20%28main%29)](https://github.com/bruzit/github-actions-and-workflows/actions?query=branch%3Amain)                                                                                                                                                                                                                                                                                                   |
| Releases         | [![Latest release](https://img.shields.io/github/v/release/bruzit/github-actions-and-workflows)](https://github.com/bruzit/github-actions-and-workflows/releases/latest) [![Commits since latest release](https://img.shields.io/github/commits-since/bruzit/github-actions-and-workflows/latest)](https://github.com/bruzit/github-actions-and-workflows/releases)                                                                                                                                                    |
| Community        | [![Stargazers](https://img.shields.io/github/stars/bruzit/github-actions-and-workflows)](https://github.com/bruzit/github-actions-and-workflows/stargazers) [![Forks](https://img.shields.io/github/forks/bruzit/github-actions-and-workflows)](https://github.com/bruzit/github-actions-and-workflows/forks) [![Contributors](https://img.shields.io/github/contributors/bruzit/github-actions-and-workflows)](https://github.com/bruzit/github-actions-and-workflows/graphs/contributors)                            |
