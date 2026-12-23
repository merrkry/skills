---
name: pr-delivery
description: Prepare, open, and babysit a PR through CI and review, merging only when explicitly asked to. Use when opening, babysitting, or merging a PR, or delivering a change via PR.
---

# PR Delivery

Carry a change to a ready PR. Merge only when explicitly asked to.

## Cleanup

If the change has gone through multiple iterations, remove temporary scaffolding and superseded paths. Rewrite if needed.

Organize commits and rebase onto the latest target branch. Inspect the full diff and rerun related checks.

## PR

Search related issues and PRs. In the PR body, use closing keywords (such as `Closes` or `Fixes`) for fully resolved issues, and reference other related issues and PRs.

## Babysit

Prefer event-driven notification tools, falling back to polling every 250 seconds.

Handle all outstanding CI failures and actionable feedback.

If the project has automated review, load `/handle-automated-review` skill and handle all review findings. Push will usually trigger a new round of review, handle all of them until they pass. Treat a rate-limited service as having no new feedback.

If a human maintainer comments, finish the fixes locally without pushing or replying, and stop for the user's review.

Keep the history readable as a series of complete changes. Fold fixes into their original commits and batch them into a single `--force-with-lease` push.

Stop babysitting when CI passes on the latest push and every actionable item is handled.

## Merge

By default, squash-merge with a commit message describing the final change. Use a non-squash merge when the PR contains multiple parallel changes or is very large, to preserve its commit history.

After merging, follow up on related issues and PRs not fully resolved: update their descriptions or add a comment noting what was covered and what remains.

## Report

Report the PR link and merged commit on the target branch. Keep a clean finish to one sentence; when stopped early or blocked, lead with what is preventing progress, what remains local, and what would unblock it.
