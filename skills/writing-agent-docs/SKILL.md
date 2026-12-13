---
name: writing-agent-docs
description: Conventions for agent instructions. Use when writing or revising skills, project docs, or agent briefs.
---

# Writing Agent Docs

Assume a capable engineer who lacks the project's context. State the outcome, the constraints that shape decisions, and how much verification is enough. Leave routine methods to the agent. Put complex mechanical procedures in scripts.

## Document roles

- Use the README for orientation and AGENTS.md or CONTRIBUTING for operations. A short repository map in AGENTS.md can help agents find the right starting point.
- In briefs, name the skills to load and state the acceptance criteria. Account for instructions the recipient already has so the brief doesn't duplicate them or expand the task.

## Skill metadata

Each `description` must say what the skill covers and when to use it.

For explicit invocation only, set both `disable-model-invocation: true` in SKILL.md frontmatter and `policy.allow_implicit_invocation: false` in `agents/openai.yaml`.

## Requirements and phrasing

Distinguish facts from instructions and defaults from hard requirements. Use lowercase RFC 2119 terms. Treat bare imperatives as `should`. Reserve `must` and `must not` for rules essential to the outcome.

## Revise for intent

When an instruction leads to the wrong choice, revisit the intent behind it. State the decision criterion and its rationale once, so the agent can handle unfamiliar cases without a growing list of exceptions.

Prose has no automatic check for contradictions, and every addition costs readers time. Review the whole document, aggressively delete or rewrite conflicting and redundant passages, and aim for no net growth. Preserve the reasons and project-specific pitfalls a new reader needs.
