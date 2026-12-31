# .github

The PR workflow baseline shared by every `stackrot` and `HallowedRS` repo.
The maintainer, and AI agents working as the maintainer, push straight to the
default branch. Everyone else's changes land through an issue and a
squash-merged pull request, with CI, a PR policy check and a Claude code
review. `CONTRIBUTING.md` explains the process.

This repo also supplies the default community health files for `stackrot`
repos that don't have their own.

## What's here

| Path | Purpose |
| --- | --- |
| `CONTRIBUTING.md` | The contribution guide each repo copies |
| `.github/pull_request_template.md` | PR template with the AI disclosure section |
| `.github/ISSUE_TEMPLATE/` | Bug, feature and chore forms |
| `.github/workflows/reusable-pr-policy.yml` | Fails a PR that doesn't close an issue or lacks the AI disclosure |
| `.github/workflows/reusable-claude-review.yml` | Runs the official `code-review` plugin and posts inline findings |
| `.github/workflows/reusable-notify.yml` | Mentions @stackrot as github-actions[bot] when something is labelled `needs-approval` |
| `.github/workflows/reusable-claude.yml` | Runs Claude when someone with write access mentions `@claude` in an issue or PR |
| `templates/workflows/` | The caller workflows each repo gets |
| `scripts/baseline` | Copies the files in and applies a repo's settings |
| `scripts/quiet` | Unsubscribes stackrot from issues and PRs agents open, and clears the notifications they cause |

## Setting up a repo

```sh
# Store the review token (from `claude setup-token`) as a repo secret. Do
# this first: the files PR runs the review check.
scripts/baseline secret TOKEN_FILE OWNER/REPO...

# Squash-only merges, auto-merge, delete merged branches, labels, and the
# default-branch ruleset requiring the policy and review checks. Rerun it
# with the repo's own CI check runs after the name once they've reported on
# a PR, so the ruleset requires them too. The names given replace any CI
# checks already required; without names, those stay as they are.
scripts/baseline settings OWNER/REPO
scripts/baseline settings OWNER/REPO "ci / test"

# Copy the guide, templates and caller workflows into a checkout. Fill in
# the guide's Development section and land it all through a PR. The PR adds
# the callers, so they run on it. Files the checkout already has are kept,
# and so is any issue form with the same label as one of ours, in place of
# ours. It flags Markdown templates that would duplicate a new form. A
# new guide loses its licence section when there's no licence file, and
# its security section when the repo is private.
scripts/baseline files /path/to/checkout

# After changing a shared file here: bring a checkout's copies up to date.
# It replaces a file only when the checkout's copy is an unedited earlier
# version of ours, and reports the ones a repo has made its own.
scripts/baseline refresh /path/to/checkout

# For an organisation on GitHub Team: a ruleset covering every repo,
# including new ones. Every repo then needs the baseline files before any
# other PR can merge.
scripts/baseline org-ruleset HallowedRS

# Just the label set: bug, feature, chore, found-in-passing,
# needs-approval and approved. Moves enhancement and documentation onto
# feature and chore, then deletes GitHub's other default labels.
scripts/baseline labels OWNER/REPO

# List active repos missing the guide, the Dependabot config, a ruleset,
# the secret, or any required check of their own when they have CI.
scripts/baseline audit
```

Agents open issues and PRs as stackrot, so GitHub notifies stackrot about
every comment and merge on them. After opening one, an agent runs
`scripts/quiet URL`. Run `scripts/quiet --sweep` by hand to catch any that
were missed. An @mention still notifies after unsubscribing, so the
approval ping gets through.

Issues and PRs from anyone else get no automated replies. `notify.yml`
assigns stackrot to them, which sends the notification.

Only list checks that run on every PR. A required check that a path filter
skips never reports, and the PR can't merge. One that a job's `if` skips
counts as passed. The policy and review checks skip Dependabot, so without a
CI check in the ruleset its PRs can merge with CI red.

A PR that changes `claude-review.yml` can't be reviewed by Claude, since
the action won't run a workflow that differs from the default branch's. The
check passes with a warning, so review those PRs with `/code-review`.

The Claude workflows name their `claude-code-action` version in the AI
disclosure. Dependabot only updates the `uses:` line, so CI fails its PR until
the prompts in both reusable workflows name the new version too.

The review token comes from a Claude subscription and lasts a year. To
rotate it, run `claude setup-token` again and rerun `scripts/baseline
secret` for every repo.
