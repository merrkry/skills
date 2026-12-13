---
name: babysit-pr
description: Manage CI failures and review comments in rounds. Use when carrying a PR through CI and review.
---

# Babysit PR

Commit the change if needed, rebase once onto the latest target branch, and open the PR if needed. Prefer event-driven notifications, falling back to polling every 250 seconds.

## Each round

Handle all outstanding failures and actionable feedback together, including unresolved threads, review bodies, and top-level comments. Keep a scratch record of each issue and action outside the repository.

- For bots, follow `/handle-automated-review`.
- If a human maintainer comments, finish the entire round locally and stop for the user's review.

Otherwise, keep the history readable as a series of complete changes. Fold fixes into their original commits and push once per round with `--force-with-lease`. Post replies and resolve handled threads only after the push succeeds so every published answer matches the code on the PR.

## When to stop

Stop when CI passes on the latest push and all actionable items are handled. Treat a rate-limited service as having no new feedback.

Stop the watcher on exit. After routine fixes and a successful review, summarize the result in one sentence. If blocked, lead with what's preventing progress, what remains local, and what decision or action would unblock it.
