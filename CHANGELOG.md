# CHANGELOG

## UNDER DEVELOPMENT marginal-action vx.x.x, xxxx-xx-xx

### Breaking Changes

### New Features

### Improvements

### Fixes

### Warnings

## marginal-action v1.5.1, 2026-12-21

### Breaking Changes

### New Features

### Improvements

- `index: python` resolves imports of the repo's own code without installing
  it. In a `src/` layout or with packages in subfolders, the index used to lose
  most calls between the repo's own files. The action now points `scip-python`
  at each package's source folder through a temporary `pyrightconfig.json`, so
  no PR code runs. A repo's own pyright config wins.

  ([PR-21](https://github.com/exactml/marginal-action/pull/21) by [@exactml](https://github.com/exactml))

### Fixes

- `index: python` works on self-hosted runners with no `pip` on `PATH`. The
  action set up Python only after building the index, so `scip-python` couldn't
  run `pip list` and every review fell back to the built-in code graph.

  ([PR-20](https://github.com/exactml/marginal-action/pull/20) by [@exactml](https://github.com/exactml))

### Warnings

## marginal-action v1.5.0, 2026-12-15

### Breaking Changes

### New Features

- New `index` input. With `index: python, typescript`, the action builds a
  SCIP index for precise callers after its own checkout, caches it per base
  commit, and writes the commit it was built from next to it. An indexer
  that fails only warns. `index-setup` runs a command first, such as
  installing dependencies.

  ([ISSUE-16](https://github.com/exactml/marginal-action/issues/16),
  [PR-17](https://github.com/exactml/marginal-action/pull/17) by [@exactml](https://github.com/exactml))

### Improvements

### Fixes

### Warnings

## marginal-action v1.4.0, 2026-12-14

### Breaking Changes

### New Features

- New `clean` input. Set it to `false` to keep files an earlier step built in
  the workspace, such as a SCIP index: the action's checkout used to delete
  them before marginal ran. The README's new Precise callers section shows
  the workflow.

  ([PR-14](https://github.com/exactml/marginal-action/pull/14) by [@exactml](https://github.com/exactml))

### Improvements

- The action installs marginal-review's `scip` and `ts` extras, so a review can
  read callers from a SCIP index and from TypeScript/JavaScript files. Before,
  marginal warned that it needed protobuf and skipped the index.

  ([PR-14](https://github.com/exactml/marginal-action/pull/14) by [@exactml](https://github.com/exactml))

### Fixes

### Warnings

## marginal-action v1.3.0, 2026-12-03

### Breaking Changes

### New Features

- The action now exposes marginal's review verdict as outputs: `conclusion`,
  `open`, `critical`, `high`, `medium`, `low`, `pre_existing` and
  `reviewed_before` (marginal-review 0.5.0 or later). The README's new
  Verdict section shows how to gate a merge on them or on the `marginal`
  check run, which needs `checks: write`.

  ([PR-12](https://github.com/exactml/marginal-action/pull/12) by [@exactml](https://github.com/exactml))

### Improvements

- `actions/checkout` and `actions/setup-python` move to v7, the versions
  marginal's own workflows run.

  ([PR-12](https://github.com/exactml/marginal-action/pull/12) by [@exactml](https://github.com/exactml))

### Fixes

### Warnings

## marginal-action v1.2.0, 2026-11-24

### Breaking Changes

### New Features

- With `marginal-version` set, the action also installs the dependency
  versions that marginal release was tested with (its release's
  `constraints.txt`), so a pinned setup no longer changes when a dependency
  releases. A release without the file installs as before and warns once;
  unpinned installs are unchanged

  ([PR-11](https://github.com/exactml/marginal-action/pull/11) by [@exactml](https://github.com/exactml))

- A merged pull request now runs `marginal propose`, which posts the rules and
  decisions it proposes when `.marginal/config.yaml` sets
  `proposals.enabled: true` (marginal-review 0.4.0 or later). Add `closed` to
  the workflow's `pull_request` types to turn it on; existing workflows are
  unchanged. A PR closed without merging, or one from a fork, is skipped

  ([PR-9](https://github.com/exactml/marginal-action/pull/9) by [@exactml](https://github.com/exactml))

### Improvements

- The README's workflow example now runs one review per PR at a time (a
  `concurrency` group keyed on the PR number, queueing rather than
  cancelling). Two pushes seconds apart used to start parallel runs that
  each missed the other's review and posted it twice. Existing workflows
  need the same block added by hand

  ([PR-6](https://github.com/exactml/marginal-action/pull/6) by [@exactml](https://github.com/exactml))

- The README's workflow example now grants `contents: write`, which marginal
  needs to resolve a review thread (a fixed or disputed finding). With only
  `pull-requests: write`, GitHub refuses with "Resource not accessible by
  integration". Existing workflows need it added by hand

  ([PR-7](https://github.com/exactml/marginal-action/pull/7) by [@exactml](https://github.com/exactml))

- The README's workflow example now also triggers on `ready_for_review`.
  marginal-review 0.2.9 skips draft PRs by default, so without it a draft
  marked ready waited for its next push to be reviewed. Existing workflows
  need `ready_for_review` added to their `pull_request` types by hand

  ([PR-8](https://github.com/exactml/marginal-action/pull/8) by [@exactml](https://github.com/exactml))

### Fixes

### Warnings

## marginal-action v1.1.2, 2026-09-12

### Breaking Changes

### New Features

### Improvements

### Fixes

- The "Post review comment" step no longer fails a forked pull request's
  run just because it never received `anthropic-api-key`/`openai-api-key`
  — GitHub doesn't forward repository secrets to `pull_request` runs
  triggered from a fork, so a `models.reviewer`-configured repo previously
  failed CI on every external contributor's PR. Now detects `marginal
  review`'s dedicated exit code for a missing-credentials failure
  (see `exactml/marginal` ISSUE-60) and, only when the run is on a forked
  PR, posts a `::notice::` and exits 0 instead. A same-repo PR missing its
  key still fails loudly, same as before — this only recognizes the case
  that isn't actually a misconfiguration

  ([exactml/marginal ISSUE-60](https://github.com/exactml/marginal/issues/60),
  [PR-4](https://github.com/exactml/marginal-action/pull/4) by [@exactml](https://github.com/exactml))

### Warnings

## marginal-action v1.1.1, 2026-09-09

### Breaking Changes

### New Features

### Improvements

### Fixes

- Installs `marginal-review[anthropic,openai]` instead of bare
  `marginal-review`. Without the extras, `models.reviewer` could never
  work regardless of API key — the provider SDK itself was never installed,
  failing with "requires its SDK to be installed" instead of running or
  even reaching a credentials check

  ([PR-3](https://github.com/exactml/marginal-action/pull/3) by [@exactml](https://github.com/exactml))

### Warnings

## marginal-action v1.1.0, 2026-09-08

### Breaking Changes

### New Features

- `anthropic-api-key` / `openai-api-key` inputs: forwarded as
  `ANTHROPIC_API_KEY`/`OPENAI_API_KEY` to the `marginal review` step, so
  `marginal`'s `models.reviewer` (see `exactml/marginal` ISSUE-21) actually
  has credentials to run with. Both optional — omit them if
  `.marginal/config.yaml` doesn't configure `models.reviewer`

  ([PR-2](https://github.com/exactml/marginal-action/pull/2) by [@exactml](https://github.com/exactml))

### Improvements

### Fixes

### Warnings

## marginal-action v1.0.0, 2026-09-08

### Breaking Changes

### New Features

- Composite action wiring [`marginal review --comment`](https://github.com/exactml/marginal):
  checks out the consuming repo (so its `.marginal/config.yaml` permissions
  are honored), installs `marginal-review` from PyPI, and posts the PR
  summary as a comment. `repo` and `pr-number` default to the triggering
  workflow's own repository/PR, so most callers only need to pass
  `github-token`

### Improvements

- Self-test CI workflow: runs the action against its own PRs via `uses: ./`,
  verified end-to-end on PR #1

### Fixes

### Warnings
