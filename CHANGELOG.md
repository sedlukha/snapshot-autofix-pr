# Changelog

All notable changes to this action are documented here. The format is based on
[Keep a Changelog](https://keepachangelog.com/en/1.1.0/), and this project
adheres to [Semantic Versioning](https://semver.org/spec/v2.0.0.html).

## [1.1.0] - 2026-07-16

### Added

- Input `fail-on-error` (default `"false"`). When `"true"`, a non-zero exit from
  `run-command` fails the action and skips the PR. Use it when `run-command`
  updates snapshots (so a baseline diff exits `0`) and a non-zero exit means a
  real test failure — e.g. Playwright with
  `--update-snapshots=all --max-failures=1`. Default keeps the old behavior:
  swallow the exit and always build the PR.

## [1.0.0] - 2026-06-29

### Added

- Initial public release.
- Composite action that runs a snapshot command updating baselines, then
  opens/updates/closes a single auto-fix PR scoped to the baseline files.
- Inputs: `token`, `run-command`, `snapshot-glob`, `base-branch`,
  `branch-suffix`, `commit-message`, `pr-title`, `pr-body`, `labels`.
- Outputs: `pr-number`, `pr-operation`.

[1.1.0]: https://github.com/sedlukha/snapshot-autofix-pr/releases/tag/v1.1.0
[1.0.0]: https://github.com/sedlukha/snapshot-autofix-pr/releases/tag/v1.0.0
