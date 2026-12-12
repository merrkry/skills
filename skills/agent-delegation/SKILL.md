---
name: agent-delegation
description: Model, effort, tool choice, and scope boundaries for subagents and threads, through native tools or T3 Code. Use before dispatching a subagent, delegating a task or review, or launching a thread.
---

# Agent Delegation

Choose the model and effort first, then the tool that can run them.

## Model and effort

Settle the configuration by how much of it is given, from any source:

1. **Full**: the provider, model, and effort are all given. Use them as given.
2. **Partial**, e.g. only a model: keep what is given, and infer the rest as in the next case. Run a GPT, Claude, or Gemini model on `codex`, `claudeAgent`, or `antigravity` respectively. On a provider other than this thread's, take the model at the same rank as this thread's.
3. **None**: use this thread's model and effort. A simpler task may take a lower model from the same family, or a lower effort:
   - Claude: Haiku < Sonnet < Opus < Fable.
   - GPT: Luna < Terra < Sol < Astra.
   - Gemini: Hydrogen < Neon. Ignore other models on `antigravity`.

An inferred effort must not be `max`, `ultra`, `ultracode`, or `ultrathink` unless this thread already runs at `max`.

## Tool

Prefer T3 Code's `delegate_task` for subagents whenever available. Otherwise, use the current provider's native tool (e.g. Claude Code's `Agent` or Codex's `spawn_agent`) if it supports the chosen model and effort.

For T3 Code, get provider and model IDs from `orchestrator_capabilities`. To run with this thread's provider, model, and options, leave `target` (`delegate_task`, `create_threads`) or `modelSelection` (`t3_thread_launch`) unset.

## Boundaries

Keep delegated work bounded to the brief so subagents neither add unnecessary process nor stall on unrelated issues:

- State the acceptance bar in the brief. A subagent must treat that bar as the whole bar and add no extra review rounds, gates, or checks above it; without an explicit bar, the change should be no worse than its base and pass its own tests.
- A subagent should block only on a failing check at its head or a real bug the change introduces, reporting pre-existing base issues in one line instead of stopping on them.
