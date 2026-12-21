---
name: ship-it
description: Take a change all the way to a PR squash-merged into the default branch, with independent review and CI handled on the way. Use when the user asks to ship, land, or deliver a change, or when the deliverable is a merged PR.
---

# Ship It

Deliver the change autonomously. By default, carry it until its PR is squash-merged into the default branch.

## Cleanup

If the design or code change has gone through multiple iterations, clean it up before the PR. Clean up temporary scaffolding or superseded paths, and organize commits. Rewrite from scratch if needed. Inspect the whole diff and rerun related checks.

## Review

CI usually runs automated review on the PR.

Consider running `/adversarial-review` before opening the PR when the change warrants high confidence before pushing, e.g. a large effective diff or intricate lifecycle handling. If the current thread uses a GPT model on `codex`, skip this step entirely. If the review stops without settling, the change hasn't reached the quality bar. Stop and report.

## PR

Run `/babysit-pr` until its loop ends.

## Merge

Squash-merge when CI passes on the latest push and every actionable item is handled. The squash commit should describe the final change. Respect branch protection and required reviews, without bypasses such as `gh pr merge --admin`.

If an unexpected issue arises that you can't resolve on your own, leave the PR unmerged, explain the blocker, and wait for the user's input.

## Report

- The PR link and the merge commit, or where it stopped and why.
- The reports of `/adversarial-review`, if it ran, and `/babysit-pr`, built from the records they kept.
