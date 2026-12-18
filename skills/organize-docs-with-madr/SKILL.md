---
name: organize-docs-with-madr
description: Organize architectural decisions and surrounding project documentation with MADR. Use only when the project uses MADR (such as docs/adr/) or the user asks to adopt it.
---

# Organize Docs with MADR

Organize architectural decisions with [MADR 4.0](https://adr.github.io/madr/) and keep the rest of the repository's documentation aligned with them. Apply this workflow only when the project uses MADR or the user asks to adopt it; do not introduce `docs/adr/` without being asked. Follow the repository's existing formatting, doc layout, and MADR conventions unless asked to restructure them.

## What belongs in MADR

Record a decision in MADR only when it is hard to reverse, surprising without context, and involves a real trade-off among viable alternatives, or when it establishes a recurring cross-module principle or an explicit non-goal worth keeping out of future work.

- **One decision per record**. Scope each record strictly by the decision named in its title. Split orthogonal decisions into separate MADR records instead of mixing unrelated axes in one option list, and merge records that are too narrow to stand alone.
- **Apply the detail test**. Before keeping any detail, ask whether it could change without revisiting the decision. If so, omit it unless it is needed to explain the trade-off.
- **Stay conceptual**. Derive the choice from the original problem, focusing on capability levels, responsibility boundaries, and shared expectations across future APIs of this kind. Even a `proposed` MADR record must not become an API specification, detailed behavior spec, per-component checklist, or implementation plan.
- **Keep specifics out**. Avoid code symbols, crate or file inventories, exact limits or timings, and concrete code walkthroughs that drift on refactoring. State that components can reuse shared code rather than listing what is currently reused, and omit deleted mechanisms or limits introduced only by a past implementation.
- **Leave non-decisions elsewhere**. Skip or delete MADR records for internal implementation routes hidden behind a boundary, routine extensions that follow directly from the existing model, unsettled questions, performance tuning that will not change the choice, and unverified experiments.

## Format defaults

When adopting MADR or when the project has no stricter convention, store records in `docs/adr/NNNN-slug.md` with a short imperative decision title, minimal frontmatter (`status` and optional `date`), and a `docs/adr/README.md` index once the set outgrows direct discovery.

- Stick to standard MADR section headings rather than inventing ad hoc sections such as `Trade-offs` or `Scope`.
- Do not fabricate weak options; omit `Considered Options` for a single-path derivation. Expand `Pros and Cons of the Options` only for strong rejected contenders, and omit a duplicate `Consequences` section when you do.

## Lifecycle and history

- **Clarify in place or supersede on material change**. Update wording, terminology, or drifted examples in place while the decision and its trade-offs still hold; supersede an old record only on material change. Before a project has external users or releases, rewriting, merging, or deleting MADR records on a pivot is fine.
- **Past design lessons**. Do not narrate rewrite chronology. Cite past design lessons only for significant design decisions, and only within the trade-off analysis of an approach (such as a considered option).
- **Exploratory projects**. `accepted` adopts an engineering direction for now rather than proving open hypotheses; keep experiments and tuning out of MADR records.

## Documentation roles

Give each fact one home per audience. Prefer existing project conventions unless asked to reorganize; once MADR owns architectural rationale and non-goals, keep surrounding docs narrow:

- **`README.md`**. Keep it to external orientation only; avoid restating MADR records, duplicating `AGENTS.md`, or documenting unstable prototype usage.
- **`AGENTS.md`**. Include minimal contributor/agent context, a short doc map, and the approval boundary for prose documentation, without architecture prose.
- **Core concept doc (`docs/design.md` or domain equivalent)**. Keep it self-contained around current concepts and relationships so readers infer capabilities; avoid referencing MADR records, `proposed` status, or API/implementation details (MADR records may link to it, not vice versa). When code shifts without breaking the model, delete stale specifics and lift back to the principle.
- **Terminology and conformance**. Add these only when needed. Remove duplicate definitions from the concept doc once a glossary exists; keep conformance notes limited to externally observable deviations so internal refactors need no edits.
- **Issues and scratch plans**. Keep roadmaps, deferred design questions, and evaluation findings in issues so the repo and issues stay self-contained; keep internal API drafts, plans, and throwaway benchmarks outside version control.

## Governance

- **Human approval for prose documentation**. During implementation tasks, you must not edit MADR records or other prose Markdown documentation without explicit approval from a human maintainer. Report doc mismatches and candidate decisions instead, and codify doc boundaries in `AGENTS.md` (or `docs/adr/README.md`) if agents repeatedly cross them.
- **Docs before large code changes**. For substantial changes, review design doc updates locally and merge them in a separate docs PR before implementing (coordinating record numbers across parallel threads); promote `proposed` to `accepted` on confirmation or verification. Landing a MADR record with code is fine when confirmed afterward.
- **Active use and checks**. Cite accepted MADR records during implementation, optimization, review, and triage to hold non-goals and honor settled trade-offs. Run the repository's existing doc and format checks before review.
