# marginal-action

[![self-test](https://github.com/exactml/marginal-action/actions/workflows/self-test.yml/badge.svg)](https://github.com/exactml/marginal-action/actions/workflows/self-test.yml)

A GitHub Action that runs [`marginal review --comment`](https://github.com/exactml/marginal)
on a pull request and posts the result as a PR comment — no local install,
no CI script of your own to maintain.

This is a thin wrapper: it installs [`marginal-review`](https://pypi.org/project/marginal-review/)
from PyPI and runs the CLI. There's no analysis here beyond what `marginal
review` itself does — see the [marginal](https://github.com/exactml/marginal)
repo for the actual review logic and its roadmap.

## Usage

```yaml
# .github/workflows/marginal.yml
name: marginal

on:
  pull_request:
    # ready_for_review: a draft is skipped (review.skip_drafts), so review it
    # once it's marked ready rather than waiting for the next push.
    # closed: a merged PR posts its knowledge proposal (proposals.enabled).
    types: [opened, synchronize, reopened, ready_for_review, closed]

# One review per PR at a time: two runs started by quick successive pushes
# would each miss the other's review and post the same header twice.
concurrency:
  group: marginal-${{ github.event.pull_request.number }}
  cancel-in-progress: false

jobs:
  review:
    runs-on: ubuntu-latest
    permissions:
      pull-requests: write
      # Resolving a review thread (marginal closes ones a later push fixed)
      # needs contents: write; marginal never pushes.
      contents: write
    steps:
      - uses: exactml/marginal-action@v1
        with:
          github-token: ${{ secrets.GITHUB_TOKEN }}
          anthropic-api-key: ${{ secrets.ANTHROPIC_API_KEY }}
```

`repo` and `pr-number` default to the repository and pull request that
triggered the workflow, so most consumers only need to pass `github-token`
(plus a provider key, if `.marginal/config.yaml` configures `models.reviewer`
— see below).

## Inputs

| Input | Required | Default | Description |
|---|---|---|---|
| `github-token` | yes | — | Token used to read the PR and post the comment. `secrets.GITHUB_TOKEN` works as long as the job has `permissions: pull-requests: write` and `contents: write`. |
| `repo` | no | current repository | GitHub repository as `owner/name`. |
| `pr-number` | no | current PR number | Pull request number. |
| `marginal-version` | no | latest | Pin a specific `marginal-review` version instead of always installing latest. A pinned version also installs the dependency versions its release was tested with (its release's `constraints.txt`); see [Pinning and upgrading](https://github.com/exactml/marginal#pinning-and-upgrading). |
| `python-version` | no | `3.11` | Python version used to run `marginal`. |
| `clean` | no | `true` | Clean the workspace before the action's checkout. Set to `false` when an earlier step built a file marginal reads, such as a SCIP index (see [Precise callers](#precise-callers)). |
| `index` | no | — | Build a SCIP index for precise callers: `python`, `typescript`, or `python, typescript`. See [Precise callers](#precise-callers). |
| `index-setup` | no | — | A command to run before indexing, such as `npm ci`. Off by default: it runs the PR's own install scripts. |
| `anthropic-api-key` | no | — | `ANTHROPIC_API_KEY`. Required only if `.marginal/config.yaml` configures `models.reviewer` with `provider: anthropic`. |
| `openai-api-key` | no | — | `OPENAI_API_KEY`. Required only if `.marginal/config.yaml` configures `models.reviewer` with `provider: openai`. |

If `models.reviewer` is configured but its matching key isn't supplied here,
`marginal review` exits non-zero with a clean `MissingCredentialsError`
message and posts nothing — it does not fall back to a metadata-only
summary. Leave `models.reviewer` unset entirely in `.marginal/config.yaml`
to skip finding generation and keep the metadata-only summary instead.

The one exception is a pull request from a fork: GitHub never forwards
repository secrets to a fork-triggered `pull_request` run, so a missing key
there doesn't mean the workflow is misconfigured — it's expected. This
action detects that case and skips the review with a `::notice::` instead
of failing the run; a same-repo PR missing its key still fails loudly as
above.

## Precise callers

marginal reads callers from a [SCIP](https://scip-code.org/) index when
`index.scip` exists in the workspace. It resolves what name matching can't:
import aliases, same-named methods on different classes, and re-exports.
Without an index, marginal uses its built-in code graph.

The easiest way is to let the action build it:

```yaml
      - uses: exactml/marginal-action@v1
        with:
          github-token: ${{ secrets.GITHUB_TOKEN }}
          anthropic-api-key: ${{ secrets.ANTHROPIC_API_KEY }}
          index: python, typescript
```

After its checkout, the action:

1. Restores an index cached for the PR's base commit.
2. If there's none, builds one at the repo root with
   `@sourcegraph/scip-python` 0.6.8 and `@sourcegraph/scip-typescript` 0.6.2,
   one file per language, joined into one `index.scip`. Next to it,
   `index.scip.commit` records the commit it was built from, so marginal
   reads the files changed since then from source (in the marginal-review
   release after 0.7.1; older versions read the index as it is).
3. Caches it. Later pushes to the PR reuse it while the base branch stays
   where it was.

Building takes the indexers' time, about 10–15 seconds per language on a
small repo and more on a large one. A restored index takes a few seconds. An
indexer that fails prints a warning, and the review goes on with the
built-in code graph for that language.

Nothing is installed first. For Python, the action points `scip-python` at
each of the repo's own packages (its `src/` folder, or its own folder) through
a temporary `pyrightconfig.json`, so imports of the repo's own code resolve
without installing it, in a `src/` layout or in subfolders like `packages/*`.
A repo with its own `pyrightconfig.json` or `[tool.pyright]` keeps it.

To resolve calls through third-party types too, set `index-setup`, for
example `npm ci` or `pip install -e .`. That command runs the PR's own install
scripts in the job that holds your API keys, so it's off by default.

Keep `context.scip_index` at its default, `index.scip`.

### Building the index yourself

For another language, or another indexer, build `index.scip` in an earlier
step and pass `clean: false`. Otherwise the action's checkout deletes every
untracked file, the index included:

```yaml
    steps:
      - uses: actions/checkout@v7
      - run: |
          npx -y @sourcegraph/scip-typescript index
          git rev-parse HEAD > index.scip.commit
        continue-on-error: true  # no index means name-match callers, not a failed job
      - uses: exactml/marginal-action@v1
        with:
          github-token: ${{ secrets.GITHUB_TOKEN }}
          anthropic-api-key: ${{ secrets.ANTHROPIC_API_KEY }}
          clean: false
```

Your own checkout still cleans the workspace at the start of the job, so on a
self-hosted runner files from earlier jobs don't reach the review. Without an
earlier checkout, leave `clean` at its default.

## Permissions

Posting a PR comment needs `permissions: pull-requests: write` on the job
(or equivalent repository/organization default). Without it, GitHub itself
will reject the API call before `marginal` ever gets a chance to run.

Resolving a review thread -- marginal does this when a later push fixed one of
its findings, or a person disputed it -- also needs `permissions: contents:
write`. With only `pull-requests: write`, GitHub answers "Resource not
accessible by integration": marginal still posts its `✅ Resolved` reply but
can't collapse the thread, and resolves it on a later run once the permission
is there. marginal never pushes to the repository, except to the one rolling
knowledge PR when `permissions.write.push: true` is set (see below).

## Verdict

From marginal-review 0.5.0, each review ends with a verdict: what is still
open on the PR. With `review.fail_on` set in `.marginal/config.yaml` (e.g.
`high`), it's `failure` while a finding the PR introduced at or above that
severity is open. marginal's exit code doesn't change with it, so gate a merge
on one of these:

- **Check run**: set `permissions.write.checks: true` in
  `.marginal/config.yaml` and add `checks: write` to the job's `permissions`.
  marginal posts a `marginal` check on the head commit, which branch
  protection can require.
- **Step outputs**: give the step an `id` and read them in a later step.

```yaml
      - uses: exactml/marginal-action@v1
        id: marginal
        with:
          github-token: ${{ secrets.GITHUB_TOKEN }}
          anthropic-api-key: ${{ secrets.ANTHROPIC_API_KEY }}
      - if: steps.marginal.outputs.conclusion == 'failure'
        run: echo "marginal has ${{ steps.marginal.outputs.open }} open finding(s)"; exit 1
```

| Output | Value |
|---|---|
| `conclusion` | `success`, `failure` (only with `review.fail_on`), or `neutral` |
| `open` | Open findings that count toward the verdict |
| `critical`, `high`, `medium`, `low` | Open findings per severity |
| `pre_existing` | Open findings about bugs already on the base branch; never fail the verdict |
| `reviewed_before` | Open minor findings on code an earlier review saw; never fail the verdict |

The outputs are empty on a run that posts a knowledge proposal, and with a
marginal-review older than 0.5.0.

## Knowledge proposals

With `closed` in the workflow's `pull_request` types, a merged PR runs
`marginal propose` instead of a review. With `proposals.enabled: true` in
`.marginal/config.yaml`, it posts one comment with the rules and decisions the
PR proposes; with it off (the default), it does nothing. A PR closed without
merging, or one from a fork (its token is read-only), is skipped with a notice.
No model call, so no provider key is used. It needs marginal-review 0.4.0 or
later; an older one skips it with a notice.

With `permissions.write.push: true` as well, marginal adds each rule and
decision as a file to one rolling *marginal: knowledge to review* PR. See
[Accepted knowledge](https://github.com/exactml/marginal#accepted-knowledge).

## Related

- [exactml/marginal](https://github.com/exactml/marginal) — the CLI and
  library this action wraps
- [ADR 0002](https://github.com/exactml/marginal/blob/master/docs/adr/0002-marginal-action-composite.md) —
  why this is a composite action rather than a Docker action
