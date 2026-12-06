# renovate-config

[![License](https://img.shields.io/github/license/alunduil/renovate-config)](LICENSE)

The shared Renovate preset for alunduil's repositories. Extend it from a
repository's `renovate.json` to take on the common dependency-update
policy.

## Use the preset

The preset does nothing until the [Renovate GitHub
app](https://github.com/apps/renovate) runs on the repository. With the
app installed, extend the preset from `renovate.json`:

```json
{
  "$schema": "https://docs.renovatebot.com/renovate-schema.json",
  "extends": ["github>alunduil/renovate-config"]
}
```

Add only repository-specific settings beside `extends`. Renovate's
onboarding PR for a new repository extends this preset automatically.

## Pin exact versions in an application

Extend the `application` preset in place of the default:

```json
{
  "$schema": "https://docs.renovatebot.com/renovate-schema.json",
  "extends": ["github>alunduil/renovate-config:application"]
}
```

Renovate opens a PR pinning every range except `peerDependencies` and
`engines`. Everything else matches the default preset. A published
library stays on the default, keeping its ranges so its consumers can
resolve shared dependencies.

## Automerge updates

Two opt-in presets merge updates once required checks pass. Extend
either one only when the branch ruleset lets Renovate merge. Add them
beside the default or `application` preset, keeping this order when
extending both:

```json
{
  "$schema": "https://docs.renovatebot.com/renovate-schema.json",
  "extends": [
    "github>alunduil/renovate-config",
    "github>alunduil/renovate-config:automerge-minor",
    "github>alunduil/renovate-config:automerge-workflow-majors"
  ]
}
```

Listed last, `automerge-minor` holds workflow majors for review,
because Renovate marks every major as breaking.

An update these presets merge keeps automerge when a merged PR had
the same title. A version can return that way when a new workflow file
pins an older release. By default, Renovate holds such a PR for
review. This has two costs:

- Closing a minor, patch, pin, or digest PR unmerged doesn't stop it,
  even one held for review. With `automerge-workflow-majors`, the same
  holds for its majors. Renovate opens the PR again on its next run.
  To skip a version, add a package rule with `allowedVersions` or
  `enabled: false` to the repository's `renovate.json`.
- An update that was merged and then reverted merges again once checks
  pass. Block the version with a package rule when reverting.

The three-day release-age wait defends against a tampered release.
Review or a CI run comes too late to catch one. Hold an update for
review only where it can break something no required check sees.

### Minor updates

The `automerge-minor` preset merges minor, patch, pin, and digest
updates, and lock file maintenance. An update that the versioning
scheme marks as breaking waits for review. Semver marks every 0.x
update, patches included. A scheme without a breaking-change rule,
such as `loose` or `regex`, marks only majors, so its 0.x minors
merge.

Three kinds of breaking update merge anyway:

- 0.x minors and patches to pre-commit hooks and GitHub Actions, which
  only change CI. Tools set by an action's inputs are excluded.
- 0.x minors and patches to dev and CI tools, such as linters, in the
  repository's own `mise.toml` or `.mise/`. Other mise files, such as
  a dotfiles repository's host config, still wait, since their tools
  run with the user's credentials.
- 0.x minors and patches to `prek`, even when an action's
  `prek-version` input sets it.

Digest updates, such as a re-pointed upstream tag, merge once they
clear the release-age wait.

Extend the preset only when required checks on every PR run the
pre-commit hooks and catch a broken dependency update. An action update
in a workflow that PRs don't trigger, such as a deploy, stays untested
until after merge.

A 0.x tool in `mise.toml` that no required check runs merges untested.
To review its updates, set `automerge: false` for it in the
repository's `renovate.json`.

A repository that pins `prek` needs a required check that runs
`prek run --all-files`, since only that check catches a broken update.
Without one, set `automerge: false` for `prek` in the repository's
`renovate.json`.

### Workflow majors

The `automerge-workflow-majors` preset merges major updates to runner
images, GitHub Actions, and pre-commit hooks. Other majors still wait
for review.

Extend it only when a required check on every PR runs each workflow
these updates touch. Otherwise a major in a workflow no PR runs, such
as a deploy, first runs after merge, on the default branch.

## Update GHC in a Haskell library

Extend the `haskell` preset beside the default:

```json
{
  "$schema": "https://docs.renovatebot.com/renovate-schema.json",
  "extends": [
    "github>alunduil/renovate-config",
    "github>alunduil/renovate-config:haskell"
  ]
}
```

Renovate opens a PR when GHC releases a patch for an exact version in
a cabal file's `tested-with`. It ignores wildcards and ranges. Workflow
variables annotated with `depName=ghc/ghc` update the same way.

Updates stay within a series: `9.12.2` can become `9.12.4`, never
`9.14.1`. Add a new series to `tested-with` yourself.

Each update is a patch, so `automerge-minor` merges it once checks
pass.

## What changes for a consuming repository

- Update PRs wait until a release is three days old. Digest updates
  wait until the tag's push date is three days old, and so do PRs
  that pin an image or action to a digest. Version pins and lock file
  maintenance carry no release date, so they skip the wait.
- Digest updates to alunduil's own packages, such as a shared workflow
  pinned to `# main`, skip the wait. A branch ref ages from its latest
  commit, so a busy branch would never clear it.
- Updates without a release date also skip the wait. These include
  Hackage releases, GHCR and MCR digests, and digests of Docker Hub
  images with more than about 1,000 tags, such as `node` and
  `postgres`. Docker Hub lists only 1,000 tags to anonymous clients,
  so Renovate gets no dates for larger images. The Dependency
  Dashboard lists this as a warning under Repository Problems.
- Automerge PRs merge once the branch ruleset's required checks pass,
  whatever other checks report. Keep automerge off in a repository
  without required checks.
- Renovate pins GitHub Actions and Docker images, dev container images
  included, to digests. Dev container features keep their tags because
  the dev container CLI rejects a feature pinned by tag and digest.
- Action and reusable workflow pins carry a full version, such as
  `# v4.2.1`. Renovate opens a PR to move a `# v4` pin to its latest
  release. A full version tag shouldn't move, so Renovate opens no PR
  when it does. New releases still arrive as version updates. Branch
  pins such as `# main` and Docker images still get digest updates.
- A `# renovate: datasource=… depName=…` comment above a `*_VERSION`
  variable in a workflow or action file lets Renovate update that
  version.
- Pre-commit hook updates, OSV vulnerability alerts, and weekly lock
  file maintenance are on.
- A pre-commit hook PR's title reads like "chore(deps): update
  renovatebot/pre-commit-hooks to v45.4.0".
- Renovate changes the files `mise lock` writes under `.mise/locks/`
  only together with `mise.lock`, which records their digest.
- Every PR carries the `dependencies` label and an OpenSSF Scorecard
  column.
- PRs open as soon as the wait clears, at most two per hour, against
  each repository's own default branch.
- When the default branch moves, Renovate rebases PRs that change a
  lockfile, such as npm, Cargo, Poetry, mise, and Terraform updates.
  Action, hook, image, Ansible Galaxy, and cabal PRs rebase only on
  conflict, so one merge doesn't restart CI on every other open PR.

## Find PRs that need attention

Failed PRs appear under `Needs me` on alunduil's Inbox board, beside
passing ones. Review requests don't identify them:

- With automerge off, Renovate requests review from alunduil when the
  PR opens.
- With automerge on, Renovate requests no review, even after a required
  check fails. It ignores check results so that an unrequired check
  can't stall a merge.
- With a CODEOWNERS file, GitHub requests code-owner review on passing
  and failing PRs that touch an owned path.

## Override the preset

A repository's `renovate.json` wins over the preset. Most fields replace
the preset's value; these merge with it instead:

| Field                 | Effect                                            |
| --------------------- | ------------------------------------------------- |
| `packageRules`        | Appended after the preset's, so yours win.        |
| `customManagers`      | Appended to the preset's managers.                |
| `addLabels`           | Adds to `labels` without dropping `dependencies`. |
| `additionalReviewers` | Adds to `reviewers` without dropping alunduil.    |

In a repository that requires up-to-date branches, ignore the rebase
preset. Otherwise a PR that falls behind waits for a conflict before
it rebases, and never automerges in the meantime. Setting `rebaseWhen`
at the top level doesn't override the preset.

```json
{
  "$schema": "https://docs.renovatebot.com/renovate-schema.json",
  "extends": ["github>alunduil/renovate-config"],
  "ignorePresets": ["github>alunduil/renovate-config:rebase-lockfiles-only"]
}
```

## Fix hooks on Renovate branches

A reusable workflow pushes pre-commit hook fixes to Renovate pull
requests. Another holds any commit Renovate didn't make, hook fixes
included, until the repository owner approves. See [Fix hooks on
Renovate branches](docs/how-to/fix-hooks-on-renovate-branches.md).

## Contributions

This preset follows the needs of alunduil's repositories and isn't
accepting contributions.
