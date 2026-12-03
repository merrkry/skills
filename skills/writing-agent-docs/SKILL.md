---
name: writing-agent-docs
description: How to write documents that agents read and act on, such as skills, AGENTS.md, READMEs, CONTRIBUTING and other project docs, and complex prompts like subagent briefs. Covers skill metadata, stating goals with bounded verification, requirement levels, phrasing, and revising. Use when creating or editing any of these.
---

# Writing Agent Docs

An agent reading the document should know what outcome is wanted, where to find what it needs, and how to tell when it is done. Assume the agent is a capable engineer who lacks only the project-specific context.

## Skill metadata

A skill's `description` must have two parts: what the skill covers, and when to use it.

For a skill that should run only on the user's explicit request, disable implicit invocation in both places, and keep them in agreement:

```yaml
# SKILL.md frontmatter
disable-model-invocation: true
```

```yaml
# agents/openai.yaml
policy:
  allow_implicit_invocation: false
```

## State goals, not procedures

Describe the outcome each part of the document wants. Leave routine procedures, such as Git operations or running a test suite, to the agent.

When a task needs several mechanical steps, e.g. multiple complex commands or conditional control flow, put them in a script instead of pseudo-code in natural language, and have the document say when to run it.

Each part should give the agent:

- enough domain knowledge to decide the next action, or to know where to look it up;
- a clear check for its own work, with effort the document bounds. When the output can't be verified cheaply, state how far the agent should go, e.g. "one manual run of the affected command is enough", so verification doesn't grow the task's scope.

## Document roles

- A project-level `AGENTS.md` may include a brief map of the repository's top-level layout, even though a search would reveal it: the file is injected automatically, so the map helps the agent start faster.
- Treat a README as the introduction to its project or module. Put operational details, such as build, test, or deploy steps, in `AGENTS.md`, CONTRIBUTING, or scripts.
- In a prompt, such as a subagent brief, account for the `AGENTS.md` files and skills the recipient can access. Don't restate their guidance; name the skills the task needs and tell the recipient to load them. State the acceptance bar explicitly so the recipient doesn't add extra checks or review rounds above it.

## Requirement levels

Reserve plain present-tense statements for facts, such as how the code behaves. Write expected behavior as an imperative or with a requirement word: "tests must pass before merging", not "tests pass before merging". Keep facts, requirements, and assumptions apart: write "by default, carry the PR until it is merged", not "the endpoint is the merged PR".

Use RFC 2119 levels in lowercase (unless the document already uses uppercase), treating a bare imperative as `should`. Reserve absolute requirements (`must`, `must not`) for rules whose violation would seriously derail the goal. For ordinary expectations, defeasible phrasing (a bare imperative, `should`, or qualifiers like `by default` and `prefer`) is more concise and natural, and gives the agent room to handle exceptions sensibly.

## Phrasing

Keep every passage concise, and state each rule once. Never emphasize a rule by piling on words, whether a long block of prose or repeating it across sections, nor with capitals or bold. When a rule isn't holding, make it sharper instead: upgrade it to `must` if it is truly non-negotiable, resolve ambiguity or contradictions elsewhere, give the brief motivation behind it, or add a counterexample.

State the behavior you want: the main case and the principle behind it, leaving exceptions to the agent's judgment. Qualify a rule with a short phrase, such as "usually" or "without explicit authorization", rather than spelling out exceptions or attaching a long `unless` clause. Keep the background behind a rule to the minimum needed for a judgment call, and leave out what the environment already provides. Describe a criterion rather than enumerating the cases it covers: an agent handed a list tends to match against it mechanically, whereas the principle lets it judge cases the list would miss.

Examples are optional, and an example reads as emphasis. Give one only when the concept is abstract, or when a specific case needs an unambiguous boundary, not to illustrate common knowledge.

Add a counterexample where the required behavior differs from obvious common practice, e.g. "run tests with `scripts/test`, not `cargo test`: the script starts the database first". When revising a document after observing real runs, you may add a counterexample naming the behavior that went wrong.

## Revising

Keep the document concise and unambiguous. Prose has no static checks, so incremental edits leave ambiguity and contradictions behind more easily than in code.

When revising, read the whole document, not just the part you're changing. Fix any passage that is ambiguous, redundant, contradicts another, or tells the agent what it would do anyway, including passages outside your change. Keep every fact and reason when rewording, especially recorded pitfalls. Leave passages that are already clear as they are.
