---
name: adversarial-review
description: Review a change in rounds, each by a fresh reviewer started through T3 Code, and handle the findings between rounds until the review settles. Use when asked to run an adversarial review, or to conduct one of its rounds as the reviewer.
---

# Adversarial Review

Have the change reviewed by a reviewer that sees only the change and its goal, not how it came about, and repeat until the review finds nothing substantial.

This skill serves two roles. If you were asked to conduct a round as the reviewer, follow only [Reviewing](#reviewing). Otherwise you run the review: follow everything else.

## Loop

Start the review after the change achieves its core goal: the feature works, the bug is fixed, the optimization shows.

Start a new reviewer for every round, so earlier rounds can't sway it: each round tests whether the whole change stands on its own, as it must for whoever reads it after delivery. That leaves you as the only one who sees across rounds.

Keep a scratch record outside the repository as you go: each handled finding with the round that raised it, and the size of the change at the start of each round. Build the report from it.

Each round, handle the findings per `/handle-automated-review` and verify the fixes yourself. Trust only that the reviewer's reported commands and outputs occurred as stated, rather than rerunning expensive checks just to verify them.

Handling every finding doesn't finish a round. Before starting the next one, review the patched change against the full record per "Fix at the scale of the problem" in `/handle-automated-review`: prefer refactoring to prevent the class of issues structurally over keeping point fixes that leave room for adjacent bugs in later rounds. When the change isn't converging, abandon patching and rework the design. After a major rework, whether from your own judgment or changed requirements, confirm the change still achieves its core goal before resuming. Repeat until the loop [stops](#stopping).

Commit the work before each round, so the reviewer's edits show up as their own diff. Treat those edits as evidence, not finished code: rework a reproduction into its long-term form when the fix needs it, e.g. a regression test that fits the suite per `/test-audit`, and revert the rest.

### Reviewer

Start it with `delegate_task`, titled with the round number, and wait until it completes:

```json
{
  "target": {
    "providerInstanceId": "codex",
    "model": "gpt-6.2-sol",
    "options": { "reasoningEffort": "high", "serviceTier": "default" }
  },
  "title": "Adversarial Review Round 1",
  "isolation": "shared",
  "mode": "wait"
}
```

If `gpt-6.2-sol` is unavailable or flagged for cybersecurity, switch to a fallback `target` for the rest of the review, preferring one on a different provider than the current thread:

- `{ "providerInstanceId": "claudeAgent", "model": "claude-opus-5-5", "options": { "effort": "high" } }`
- `{ "providerInstanceId": "antigravity", "model": "gemini-4-neon", "options": { "thought_level": "high" } }`

Count a round only when the reviewer reviews the change: on a handoff or transient failure, fix and retry as the same round; if no listed target can run, stop and report.

### Brief

Ask the reviewer to conduct a round per `/adversarial-review`, without restating the skill's requirements.

Beyond that, the brief must contain only:

- the original baseline and full scope of the change, e.g. `origin/main...HEAD` plus uncommitted changes;
- the original problem, as the user or the issue stated it;
- the goal of the change: the observable outcome and the evidence that shows it, not the means used to get there. Include a constraint only when it is visible to users or callers, or stated by the user as a need rather than a means;
- what matters most: which parts the goal rests on and which are secondary, e.g. a development tool, so the reviewer focuses where a problem costs most;
- a few confirmed pointers into the code, e.g. entry points and key call sites: hints to get started fast, not a map or explanation of how the change works;
- the verification already done: how we confirmed the core goal and the current state of project checks, e.g. "the full test suite passes", not what was added to get there.

It must leave out the round number, earlier rounds and findings, how they were handled, and any intermediate state of the rework. It must not ask the reviewer to verify earlier fixes, narrow the diff to recent commits, or confirm the change is ready, e.g. "verify the round 2 fixes in `abc..def`": that anchors it on those fixes and biases it toward signing off instead of finding bugs.

It must also leave out the design: how the change works, the decisions behind it, and the limitations it accepts. The reviewer reads the design from the code and its docs, as every later reader will. A brief that explains or defends the design hides whether they convey it, and confines the reviewer to looking for bugs inside mechanisms it was told to take as given. E.g. state the goal as "importing a 1 GB file stays under 200 MB of memory, shown by the import benchmark", not as "rows are streamed through a bounded queue".

When you want the brief to explain a decision or to call a limitation accepted, the code doesn't convey it yet: change the code or its docs per `/handle-automated-review`, and keep the brief as it was. From one round to the next, update the brief only where its facts changed, e.g. affected paths, pointers, or verification results.

## Stopping

Stop the review when either:

- the review has converged and settled, so the change is ready to deliver;
- the review can't converge within the current goal and requirements: a viable way forward requires a major compromise visible from outside the program, or rethinking the implementation still doesn't settle it.

The review has settled when a full round returns only findings that are rejected or no longer significant, judged by likelihood and consequences weighted by the brief's priorities; a round that only verified earlier fixes or skipped part of the diff doesn't settle it. Settling doesn't require a zero-finding round: fix any minor findings worth taking and stop, rather than spending extra rounds polishing minor points or secondary parts. This call is yours without asking the user or the reviewer.

When the review stops without settling, the change hasn't met the quality bar: without explicit prior authorization from the user, you must treat the work as blocked and stop.

## Report

Report why the loop stopped and how many rounds ran, then every finding on one line each, as `Round N / aspect / summary: outcome, what you did`, with N the round that raised it and the outcome from `/handle-automated-review`. E.g.:

```
Settled after 2 rounds: round 2 raised only a minor naming issue, fixed without another round.

- Round 1 / Correctness / `import` overwrites existing rows when two files share an ID: different fix, keyed rows on (file, ID) instead of rejecting duplicate IDs; turned the reviewer's reproduction into a regression test.
- Round 1 / Correctness / `--port` accepts 0: rejected, 0 asks the OS for a free port, which the test harness relies on; documented this in the flag's help text.
- Round 1 / Quality / retry progress tracked in three booleans that drift apart: different fix, redesigned as a `RetryState` enum instead of syncing the flags.
- Round 2 / Quality / `retry_count` also counts the first attempt: as suggested, renamed to `attempt_count`.
```

When the review stops without settling, also cover:

- **Where findings concentrated**: which parts of the change drew the most issues and need rework.
- **Why it didn't settle, and alternatives to propose**: why the review kept finding problems, along with concrete options that step outside the current approach for the user to decide on, e.g. dropping a guarantee or feature behavior, or taking a different implementation path.

## Reviewing

Review the full change from scratch against its baseline and goal, even if the brief mentions earlier rounds or fixes, and reply with your findings. Don't judge whether the review has settled. The brief leaves the design out on purpose: read it from the code and its docs.

- Trust the check and verification results the brief reports instead of rerunning them, and run only what confirms a specific finding.
- Spend your attention on the parts the brief says the goal rests on. In a part it names as secondary, report only a problem that keeps that part from doing its job.
- For correctness and performance findings, prove the failure with a run against the real code whenever feasible (e.g. a failing test, reproduction script, or command output showing the wrong behavior or measurement), and report the exact command and output. You may edit any file to reproduce it, but must leave the problem itself unfixed and list the edits in the finding. When a bug cannot be run directly, explain why and give a complete trigger path: the input or state, the steps, and the wrong result.
- Cover aspects including, but not limited to:
  - Correctness: whether the change accurately achieves the original goal.
  - Performance.
  - Quality: whether the code and docs are easy to understand, and whether the change is lean. `/test-audit` sets the bar for tests. A change usually falls short of lean in one of two ways:
    - Unrelated edits: parts, including tests and docs, that could be reverted without changing what the change does.
    - Over-engineering: a simple problem solved in an overly complex way, or a mechanism, feature, or guarantee the goal doesn't need.
- Question whether each mechanism should exist, not only whether it works. No run can prove that one shouldn't, so the evidence for such a finding is: what the goal requires, how the goal is met without the mechanism or with a simpler one, and which code that would delete.
- When several problems trace back to one mechanism, report the mechanism as one finding with the problems as its evidence. A finding per problem invites a patch per problem, each adding to the mechanism.
- Request no change for a speculative risk that doesn't occur under the current code and setup, e.g. one that only matters after a future change or under a different deployment model.
- Treat naming and doc quality problems (e.g. inaccurate names, or verbose, unclear, or inconsistent docs) as blocking, not polish.
- Report every blocking finding and leave out nitpicks and matters of taste. Don't grade findings by severity (e.g. Major/Critical, P0/P1), since every finding is blocking. The count has no target: report none if there are none, and don't hold any back, since anything omitted costs another round.
- Report each finding with its aspect, location, problem, evidence, and suggested fix, and nothing else.
