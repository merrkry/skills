---
name: adversarial-review
description: Independent review in rounds. Use when asked to run an adversarial review or serve as its reviewer.
---

# Adversarial Review

Each round tests whether the whole change stands on its own for a new reader. Give each reviewer a fresh view of the original problem. Only the host sees the history across rounds.

If assigned a single round, follow only [Reviewing](#reviewing).

## Running the review

Start once the core goal is demonstrably met. Commit the change before each round to isolate reviewer edits. Keep a record outside the repo of the change size and findings by round.

Start a fresh reviewer each round with T3 Code's `delegate_task`. Number the title and wait for completion.

```json
{
  "target": {
    "providerInstanceId": "codex",
    "model": "gpt-6.3-astra",
    "options": { "reasoningEffort": "high", "serviceTier": "default" }
  },
  "title": "Adversarial Review Round 1",
  "isolation": "shared",
  "mode": "wait"
}
```

If the primary model is unavailable or flagged for cybersecurity, use a fallback for the remaining rounds, preferring a different provider from the host.

- `{ "providerInstanceId": "claudeAgent", "model": "claude-opus-5-5", "options": { "effort": "high" } }`
- `{ "providerInstanceId": "antigravity", "model": "gemini-4-neon", "options": { "thought_level": "high" } }`

Retry interrupted rounds under the same number. Count only completed reviews. Stop and report if no listed target can run.

### Brief

Ask for one round per `/adversarial-review`. Include only the following.

- The original baseline and full scope of the change.
- The original problem, observable goal, and constraints imposed by the user or visible to callers.
- What matters most to the original goal. Keep that focus unless the requirements change.
- A few confirmed entry points, evidence that the goal is met, and current check results.

Leave out round history and requests to verify earlier fixes. They focus attention on recent edits. Leave implementation details, design rationale, and accepted limitations for the reviewer to discover in the code and docs.

### Between rounds

Treat reviewer edits as evidence. Revert them by default, keeping a reproduction only when it catches a realistic regression and survives refactoring. Trust the reported commands and outputs, but judge the conclusions yourself.

Load `/handle-automated-review` and apply it to each round's findings in light of earlier rounds. Verify your fixes and confirm the core goal again after major rework.

### Stopping

Repeat with a fresh reviewer until the change settles or progress stalls. The host decides which findings block the goal based on their likelihood and impact.

- **Settled**. A full review leaves only rejected or minor findings. Address worthwhile minor items without another round.
- **Stuck**. Redesign hasn't resolved the recurring problems or progress requires a major external compromise. Stop, present the options, and wait for the user's decision.

Report the round count and stopping reason. Give one line per finding with its round, aspect, issue, outcome, and action. If unsettled, explain where problems cluster, why they persist, and the alternatives.

## Reviewing

Review the full change against its original goal, including correctness, performance, clarity, and whether tests independently verify real behavior and survive refactoring. Trust the reported checks. Run only what helps establish a finding. Leave bugs unfixed and list any edits you made to reproduce them.

Report all blocking findings grounded in the current code and setup, without severity grades. For supporting code, report only problems that keep it from serving its purpose. Group problems with a common cause into one finding so the host can address them together.

Give each finding's aspect, location, problem, evidence, and suggested fix.

- For correctness or performance, include the reproduction command and output when feasible. Otherwise explain why and give the full trigger path.
- Question whether each mechanism is needed. For unnecessary complexity, show how a simpler design meets the goal and what it removes.
