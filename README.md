# Snapshot auto-fix PR

A composite GitHub Action that runs a visual-snapshot command which updates
baselines, then opens, updates, or closes **a single auto-fix pull request**
carrying only the changed snapshot files.

It is **capture-agnostic**: it does not care how the screenshots are produced
(Playwright, Storybook, your own script) — only *which command to run* and
*where the baselines live*.

```yaml
- uses: sedlukha/snapshot-autofix-pr@v1
  with:
    token: ${{ secrets.PAT_TOKEN }}
    run-command: pnpm run e2e -- --update-snapshots=all
```

## Why

When visual tests fail because the UI legitimately changed, someone has to
regenerate the baselines and commit them. This action automates that loop:

- On every run it executes your snapshot command with `--update-snapshots`
  (or equivalent) and **never aborts on a diff** — a snapshot mismatch is the
  expected case, not an error.
- It commits **only** the baseline files (scoped by `snapshot-glob`), so test
  artifacts, lockfile churn, and `test-results/` never leak into the PR.
- It maintains exactly **one** auto-fix PR per branch:
  - **created** when new baseline changes appear,
  - **updated** when they change again,
  - **closed** automatically once the baselines are back in sync (e.g. after
    you merge the PR), deleting the stale branch.

Review the image diff in the PR, merge to adopt the new baselines. Done.

## Usage

```yaml
name: visual-snapshots

on:
  pull_request:

jobs:
  snapshots:
    runs-on: ubuntu-latest
    permissions:
      contents: write
      pull-requests: write
    steps:
      - uses: actions/checkout@v4
      - uses: actions/setup-node@v4
        with:
          node-version: 20
      - run: npm ci
      - run: npx playwright install --with-deps

      - uses: sedlukha/snapshot-autofix-pr@v1
        with:
          token: ${{ secrets.PAT_TOKEN }}
          run-command: npx playwright test --update-snapshots
```

More examples in [`examples/`](./examples).

### Token

Pass a **Personal Access Token** (`secrets.PAT_TOKEN`) rather than the built-in
`GITHUB_TOKEN`. PRs opened by `GITHUB_TOKEN` [do not trigger further workflow
runs](https://docs.github.com/en/actions/security-guides/automatic-token-authentication#using-the-github_token-in-a-workflow),
so your CI would not run on the auto-fix PR. A PAT (classic, `repo` scope, or a
fine-grained token with *Contents* + *Pull requests* read/write) avoids that.

## Inputs

| Input            | Required | Default                      | Description |
| ---------------- | :------: | ---------------------------- | ----------- |
| `token`          |   yes    | —                            | Token used to push the auto-fix branch and open the PR. Prefer a PAT so the PR triggers CI. |
| `run-command`    |    no    | `""`                         | Command that runs the snapshot tests with baseline updating. Runs with continue-on-error semantics. Leave empty to only diff + PR an already-updated working tree. **Executed verbatim as a shell command — never pass untrusted input.** |
| `snapshot-glob`  |    no    | `**/__screenshots__/**`      | Git pathspec of the baseline files. Only these paths are committed to the PR. |
| `base-branch`    |    no    | PR head / pushed branch      | Branch the auto-fix PR targets. |
| `branch-suffix`  |    no    | `-auto-fix`                  | Suffix appended to `base-branch` for the auto-fix branch. |
| `commit-message` |    no    | `chore: update visual snapshots` | Commit message for the snapshot update. |
| `pr-title`       |    no    | `chore: update visual snapshots` | Title of the auto-fix PR. |
| `pr-body`        |    no    | _(see action.yml)_           | Body of the auto-fix PR. |
| `labels`         |    no    | `automated-pr`               | Comma- or newline-separated labels applied to the PR. |
| `fail-on-error`  |    no    | `"false"`                    | When `"true"`, a non-zero exit from `run-command` fails the action and skips the PR. Use it when `run-command` updates snapshots (so a baseline diff exits `0`) and a non-zero exit means a real test failure. Default keeps the old behavior: swallow the exit and always build the PR. |

## Outputs

| Output         | Description |
| -------------- | ----------- |
| `pr-number`    | Number of the created/updated auto-fix PR (empty if none). |
| `pr-operation` | What happened to the PR: `created` \| `updated` \| `closed` \| `none`. |

## How it works

Under the hood the action wraps
[`peter-evans/create-pull-request`](https://github.com/peter-evans/create-pull-request)
(pinned by commit SHA). Its `add-paths` is set to `snapshot-glob`, which is what
keeps the PR scoped to baseline files only. When that diff is empty, the
upstream action deletes the branch and GitHub closes the now-stale PR.

## Security

`run-command` is executed **verbatim** in a `bash` step. This is intentional —
you decide which command updates your baselines — but it means you must treat it
as trusted configuration. Do not interpolate untrusted input (e.g. PR titles,
issue bodies) into it.

## License

[MIT](./LICENSE) © Artur Sedlukha
