# Check the dev container

A dev container can build and still fail its user: a `mise` tool that
never installed, a hook shim calling a runner the container lacks, or a
feature that installs but doesn't run. `check-devcontainer.yml` builds the
repository's `.devcontainer/devcontainer.json` on each pull request and
checks for each of these inside the running container.

This guide is for maintainers of a repository with a dev container
that installs its tools with `mise` and runs its hooks with `prek`.

## Call the workflow

Add a job to a workflow triggered by `pull_request:` with no `paths:`
filter. A `paths:` filter skips some pull requests. A skipped pull
request reports no check, so a ruleset that requires the check blocks
it.

Replace `SHA` with a commit on `main`, and keep the `# main` comment:
Renovate updates the pin only through it.

```yaml
jobs:
  check-devcontainer:
    name: Check the dev container
    uses: alunduil/renovate-config/.github/workflows/check-devcontainer.yml@SHA # main
    permissions:
      contents: read
    with:
      commands: |
        node --version
        claude --version
```

List one command per dev container feature in `commands`, since the
other checks never call most features. The input is optional.

The workflow reads no secrets and needs only `contents: read`, so a
repository under another account can call it if that account's Actions
policy allows workflows from other owners.

To require the check, add the context `Check the dev container /
Smoke-test the dev container` to the repository's ruleset. The context
starts with the calling job's `name`.

## What the check runs

The workflow builds and starts the container, then runs these checks
inside it:

1. `mise ls --missing` prints nothing.
2. `prek run --all-files` passes.
3. A commit on a scratch branch succeeds with the repository's hooks.
   If the container's setup, such as `postCreateCommand`, installs a
   pre-commit hook, the commit uses that hook. Otherwise the check runs
   `prek install` for the `pre-commit` and `commit-msg` hooks.
4. Each command in `commands` exits zero.

Every check runs even when an earlier one fails, so a red run names
each check that broke, with its output.

## Known limits

- The build pulls images and features anonymously, so it can hit a
  registry's rate limit for anonymous pulls, such as Docker Hub's or
  GitHub's.
- Features built on nanolayer's `gh-release` installer, such as
  devcontainers-extra's `mise`, call the GitHub API without a token
  while they install, so GitHub's anonymous rate limit can fail the
  build. [alunduil-infrastructure#1146][install-route] tracks changing
  that install route.
- The check builds only `.devcontainer/devcontainer.json`, not other
  configurations under `.devcontainer/`.

[install-route]: https://github.com/alunduil/alunduil-infrastructure/issues/1146
