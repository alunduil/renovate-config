# Merge Renovate pull requests when checks pass

Renovate merges pull requests only during its runs, which can be hours
apart. `request-renovate-run.yml` requests a run when a pull request
passes its required checks.

This guide is for maintainers of a repository in `alunduil`,
`dungeon-studio` or `qua-world`. It assumes Renovate already automerges
updates there.

## Before you start

- The repository has an open Dependency Dashboard issue.
- A ruleset on the default branch lists the required checks. The
  workflow ignores classic branch protection.

## Find the check workflows

List the required checks:

```bash
gh api repos/OWNER/REPO/rules/branches/BRANCH \
  --jq '.[] | select(.type == "required_status_checks")
    | .parameters.required_status_checks[].context'
```

Note the `name:` of every workflow that reports one of these checks.

## Call the workflow

Add `.github/workflows/dependency-dashboard.yml`:

```yaml
name: Dependency Dashboard

# List every workflow that reports a required check: any can finish last.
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

Replace the `workflows:` list with the names you noted, and `SHA` with a
commit on `main`. Keep the `# main` comment: Renovate updates the pin
only through it.

If the repository runs zizmor, add `dependency-dashboard.yml` to the
`dangerous-triggers` ignore list in its configuration. The trigger is
safe here because the workflow never runs code from the pull request.

## Check that it works

Merge the caller first: GitHub runs `workflow_run` workflows only from
the default branch. After a Renovate pull request passes its required
checks, open the latest `Dependency Dashboard` run in the Actions tab.
Its log says whether it ticked the dashboard's run-again box, and if
not, why.

## Pull requests that still wait

A green pull request waits for Renovate's next scheduled run when:

- A job that isn't required fails in the last check workflow to finish.
- Another service, such as Codecov, reports a required status after the
  last check workflow finishes.
