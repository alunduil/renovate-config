# Merge Renovate pull requests when checks pass

Renovate merges a green pull request only during a run, and passing
checks don't start one. `request-renovate-run.yml` requests a run by
ticking the Dependency Dashboard's run-again box once a pull request's
required checks pass.

This guide is for maintainers of a repository in `alunduil`,
`dungeon-studio` or `qua-world`.

## Before you start

- Renovate automerges updates in the repository.
- The repository has an open Dependency Dashboard issue.
- A ruleset on the default branch lists the required checks. The
  workflow doesn't read classic branch protection. With no required
  checks in a ruleset, every successful run requests a Renovate run.

## Find the check workflows

List the required checks:

```bash
gh api repos/OWNER/REPO/rules/branches/BRANCH \
  --jq '.[] | select(.type == "required_status_checks")
    | .parameters.required_status_checks[].context'
```

Note the `name:` of each workflow that reports one of them. Any of them
can finish last. If the last one is missing from the caller, the pull
request waits for Renovate's schedule.

## Call the workflow

Add `.github/workflows/dependency-dashboard.yml`. Replace the
`workflows:` list with the names you noted, and `SHA` with a commit on
`main`. Keep the `# main` comment: Renovate updates the pin only through
it.

```yaml
name: Dependency Dashboard

on:
  workflow_run:
    workflows: [CI, PR Title]
    types: [completed]
    branches: ['renovate/**']

permissions: {}

jobs:
  request-renovate-run:
    name: Request a Renovate run
    uses: alunduil/renovate-config/.github/workflows/request-renovate-run.yml@SHA # main
    permissions:
      checks: read
      issues: write
      pull-requests: read
      statuses: read
```

Pass no secrets.

If the repository runs zizmor, add `dependency-dashboard.yml` to the
`dangerous-triggers` ignore list in its zizmor configuration. The
workflow checks out no code, and it only compares the pull request body
against a fixed string.

## Check that it works

`workflow_run` uses the copy of the caller on the default branch, so the
pull request that adds it can't test it. After merging, open the
`Dependency Dashboard` workflow in the Actions tab. When a Renovate pull
request passes its last required check, the run's notice names the pull
request and the dashboard it ticked.

A run that ticks nothing logs the reason, such as a required check that
hasn't passed or a pull request without automerge.

Two kinds of pull request still wait for Renovate's schedule:

- One where the last check workflow fails, even if the job that failed
  isn't required.
- One where a required status from outside GitHub Actions, such as
  Codecov's, arrives after the last check workflow finishes.
