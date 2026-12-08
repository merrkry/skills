---
name: adversarial-review
description: Review a change in rounds, each by a fresh reviewer started through T3 Code, and handle the findings between rounds until the review settles. Use when asked to run an adversarial review, or to conduct one of its rounds as the reviewer.
---

# Adversarial Review

Have the change reviewed by a reviewer that sees only the change and its goal, not how it came about, and repeat until the review finds nothing substantial.

This skill serves two roles. If you were asked to conduct a round as the reviewer, follow only [Reviewing](#reviewing). Otherwise you run the review: follow everything else.

## Loop

Start the review after the change achieves its core goal: the feature works, the bug is fixed, the optimization shows.

Start a new reviewer for every round so earlier rounds can't sway it: each round tests whether the whole change stands on its own, as it must for future readers. You are the only one who sees across rounds.

Keep a scratch record outside the repository: each handled finding with the round that raised it, and the change's size at the start of each round. Build the report from it.

Commit the work before each round so the reviewer's edits show up as their own diff. Treat those edits as evidence, not finished code: revert them by default; turn a reproduction into a lasting test only when you judge it worth keeping per `/test-audit`.

Each round, handle the findings per `/handle-automated-review` and verify the fixes yourself. Trust only that the reviewer's reported commands and outputs occurred as stated, instead of rerunning expensive checks just to verify them.

Before starting the next round, review the patched change against the full record per "Fix at the scale of the problem" in `/handle-automated-review`: prefer a structural refactor over point fixes that invite adjacent bugs, and rework the design if the change isn't converging. After any major rework, confirm the core goal still holds before resuming. Repeat until the loop [stops](#stopping).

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

If `gpt-6.2-sol` is unavailable or flagged for cybersecurity, switch to a fallback `target` for the rest of the review, preferring a provider different from the current thread:

- `{ "providerInstanceId": "claudeAgent", "model": "claude-opus-5-5", "options": { "effort": "high" } }`
- `{ "providerInstanceId": "antigravity", "model": "gemini-4-neon", "options": { "thought_level": "high" } }`

Count a round only when the reviewer actually reviews the change: on a handoff or transient failure, fix and retry as the same round; if no listed target can run, stop and report.

### Brief

Ask the reviewer to conduct a round per `/adversarial-review`, without restating the skill's requirements.

Beyond that, the brief must contain only:

- the original baseline and full scope of the change, e.g. `origin/main...HEAD` plus uncommitted changes;
- the original problem, as the user or issue stated it;
- the goal: the observable outcome and the evidence showing it, not the implementation. Include a constraint only if it is externally visible or stated by the user as a need rather than a means;
- priorities: which parts the goal rests on and which are secondary (e.g. a dev tool); these must come from the original requirements, never from what an earlier round reworked;
- a few confirmed code pointers (entry points, key call sites): starting hints, not a map or explanation;
- verification done: how the core goal was confirmed and the current state of project checks (e.g. "the full test suite passes"), not what was added to get there.

It must leave out round numbers, prior rounds, findings, and rework. It must not steer the reviewer toward recent rework, narrow the diff to recent commits, or ask it to verify earlier fixes or confirm readiness (e.g. "verify the round 2 fixes in `abc..def`"): that anchors it on those fixes and biases it toward signing off instead of finding bugs.

It must also leave out the design: how the change works, the decisions behind it, and accepted limitations. The reviewer reads the design from the code and docs, as later readers will; explaining it in the brief hides whether they convey it and confines the reviewer to mechanisms it was told to assume (e.g. say "importing a 1 GB file stays under 200 MB of memory, shown by the import benchmark", not "rows are streamed through a bounded queue").

If you feel the brief needs to explain a decision or an accepted limitation, update the code or docs per `/handle-automated-review` instead. Between rounds, update only facts that changed (affected paths, pointers, verification), keeping priorities unchanged unless the requirements changed.

## Stopping

Stop when either:

- **Settled**: a full round (not one that only verified earlier fixes or skipped part of the diff) returns only rejected or minor findings. Fix minor findings worth taking and stop instead of running extra rounds on minor points or secondary parts.
- **Stuck**: converging within the current goal requires a major externally visible compromise, or reworking the design still doesn't settle it. Without explicit prior authorization from the user, you must treat the work as blocked and stop.

Although the reviewer reports every finding as blocking, you decide whether each finding is blocking and whether the review has settled, without asking the user or the reviewer: weigh its likelihood and consequences against the original requirements and design.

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

- **Where findings concentrated**: which parts drew the most issues and need rework.
- **Why it didn't settle, and alternatives**: why problems kept surfacing, plus concrete options outside the current approach for the user to decide on (e.g. dropping a guarantee or feature, or taking a different implementation path).

## Reviewing

Review the full change from scratch against its baseline and goal, even if the brief mentions earlier rounds or fixes, and reply with your findings. Don't judge whether the review has settled. The brief leaves the design out on purpose: read it from the code and docs.

- Trust the check and verification results in the brief instead of rerunning them; run only what confirms a specific finding.
- Focus on the parts the brief says the goal rests on. In secondary parts, report only problems that keep them from doing their job.
- For correctness and performance findings, prove the failure against the real code when feasible (failing test, reproduction script, or command output) and report the exact command and output. You may edit any file to reproduce it, but must leave the bug unfixed and list those edits. When a bug cannot be run directly, explain why and give a complete trigger path (input or state, steps, wrong result).
- Cover correctness (whether the change meets the original goal), performance, quality (code and doc clarity, tests per `/test-audit`, and leanness), and any other relevant aspects. A change usually falls short of lean in two ways:
  - Unrelated edits: code, tests, or docs that could be reverted without changing what the change does.
  - Over-engineering: an overly complex solution, or a mechanism, feature, or guarantee the goal doesn't need.
- Question whether each mechanism should exist, not only whether it works. Support such a finding with what the goal requires, how a simpler approach meets it, and which code that would delete.
- When several problems trace to one mechanism, report the mechanism as one finding with those problems as evidence (separate findings invite separate patches that bloat it).
- Don't report speculative risks that don't occur under the current code and setup (e.g. only after a future change or under another deployment model).
- Report every blocking finding, including naming and doc quality problems (inaccurate names, or verbose, unclear, or inconsistent docs), and leave out nitpicks and matters of taste. Don't grade severity (e.g. Major/Critical, P0/P1). The count has no target: report none if none exist, and hold none back since anything omitted costs another round.
- Format each finding with only its aspect, location, problem, evidence, and suggested fix.
