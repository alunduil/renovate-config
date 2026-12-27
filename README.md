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

The opt-in `automerge-minor` preset merges updates once required checks
pass. Extend it only when the branch ruleset lets Renovate merge. Add it
beside the default or `application` preset:

```json
{
  "$schema": "https://docs.renovatebot.com/renovate-schema.json",
  "extends": [
    "github>alunduil/renovate-config",
    "github>alunduil/renovate-config:automerge-minor"
  ]
}
```

The preset merges version, digest, pin, and lock file updates, majors
and 0.x updates included. Remove `automerge-workflow-majors` from
`extends`: it no longer does anything.

A version update without a release date, such as a Hackage release,
waits for review. The three-day release-age wait can't apply to it.
These undated updates still merge:

- Pre-commit hooks and GitHub Actions, which only change CI.
- Tools in the repository's own `mise.toml` or `.mise/`, but not other
  mise files, such as a dotfiles repository's host config.
- Releases from alunduil, dungeon-studio, or qua-world. Hackage gives
  no source to match, so alunduil's Hackage packages need the `haskell`
  preset.

A PR that replaces a dependency with another, or rolls back to an
earlier version, also waits for review.

When a preset holds a PR, the PR's body names the [merge
policy](https://github.com/alunduil/renovate-config/issues/292) rule
and says what to do before merging.

Renovate normally holds an update for review when a merged PR had the
same title, such as when a new workflow file pins an older release.
The preset keeps automerge on for these updates, at two costs:

- A PR closed unmerged reopens on the next run, even one held for
  review. To skip a version, add a package rule with `allowedVersions`
  or `enabled: false` to the repository's `renovate.json`.
- A reverted update merges again once checks pass. Block the version
  with a package rule when reverting.

The three-day release-age wait defends against a tampered release.
Review or a CI run comes too late to catch one. Hold an update for
review only where it can break something no required check sees: set
`automerge: false` for that dependency in the repository's
`renovate.json`.

Explain a repository's own hold in that rule's `prBodyNotes`. If a rule
sets `automerge: true` on undated updates, also set
`"prBodyDefinitions": { "Hold": "" }` in it. Otherwise the PR merges
while its body says it's held.

Extend the preset only when required checks on every PR run the
pre-commit hooks and catch a broken dependency update. An action update
in a workflow that PRs don't trigger, such as a deploy, stays untested
until after merge, and so does a tool in `mise.toml` that no required
check runs.

A repository that pins `prek` needs a required check that runs
`prek run --all-files`, since only that check catches a broken update.

### Automerge dev container updates

Under `automerge-minor`, new versions of dev container features and
Microsoft's base images wait for review, because their registries give
no release date. To merge them once checks pass, majors included, extend
`automerge-devcontainer` after `automerge-minor`:

```json
{
  "$schema": "https://docs.renovatebot.com/renovate-schema.json",
  "extends": [
    "github>alunduil/renovate-config",
    "github>alunduil/renovate-config:automerge-minor",
    "github>alunduil/renovate-config:automerge-devcontainer"
  ]
}
```

Extend it only when a required check builds the dev container and
reports on every PR. Without that check, a broken feature or image
merges.

The preset covers features and images in `.devcontainer/`, including
images in a Dockerfile there. Replacements and rollbacks still wait for
review. To hold one feature or image, set `automerge: false` for it in
the repository's `renovate.json`.

## Update a Haskell library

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

The preset also merges alunduil's own Hackage packages. Hackage gives
no release date, so `automerge-minor` would otherwise hold them for
review. List `haskell` after `automerge-minor` in `extends`, because
the later preset wins.

To merge updates to packages only the test suites use, extend
`haskell-test-only` after `automerge-minor` and name the packages:
`github>alunduil/renovate-config:haskell-test-only(QuickCheck, tasty)`.
Name a package only if no library or executable depends on it.
Renovate can't tell a test suite's dependencies from a library's, so
each repository lists its own. Under `automerge-minor`, every other
Hackage update waits for review.

## What changes for a consuming repository

- Update PRs wait until a release is three days old. Digest updates
  wait until the tag's push date is three days old, and so do PRs
  that pin an image or action to a digest. Version pins and lock file
  maintenance carry no release date, so they skip the wait.
- Releases from alunduil, dungeon-studio, and qua-world skip the wait,
  including digest updates to a shared workflow pinned to `# main`. A
  branch ref ages from its latest commit, so a busy branch would never
  clear it.
- Updates without a release date skip the wait. These include
  Hackage releases, GHCR and MCR digests, and digests of Docker Hub
  images with more than about 1,000 tags, such as `node` and
  `postgres`. Docker Hub lists only 1,000 tags to anonymous clients,
  so Renovate gets no dates for larger images. The Dependency
  Dashboard lists this as a warning under Repository Problems. Under
  `automerge-minor`, an undated version update waits for review, while
  an undated digest merges.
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
| `prBodyNotes`         | Added below the preset's notes on the same PR.    |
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
requests. A pull request with a fix can automerge without approval. See
[Fix hooks on Renovate
branches](docs/how-to/fix-hooks-on-renovate-branches.md).

## Merge Renovate pull requests when checks pass

Renovate merges PRs only during its runs, which can be hours apart. A
reusable workflow requests a run once a PR's required checks pass. See
[Merge Renovate pull requests when checks
pass](docs/how-to/merge-renovate-pull-requests-when-checks-pass.md).

## Contributions

This preset follows the needs of alunduil's repositories and isn't
accepting contributions.
