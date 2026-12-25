---
name: software-engineering
description: Engineering principles for design, testing, benchmarks, and docs. Use for any software engineering task.
---

# Software Engineering

Optimize for the next person who has to review, maintain, or extend the code.

## Decisions

Settle implementation details yourself. Use a small experiment or prototype when observation can settle a choice. Reserve questions for product or preference tradeoffs. Explain decisions that shape the whole deliverable, including public interfaces, data formats, dependencies, and compatibility.

## Dependencies

Prefer established, well-maintained libraries and tools for problems the ecosystem already solves. When starting a project or adding a dependency, toolchain, or runtime, resolve the latest version the project allows via the package manager or a web search.

## Principles

### Minimize reader load

Judge simplicity by how much a reader has to trace and hold in mind. Make it easy to see where a value comes from, who owns it, and what can change it. Prefer straightforward repetition to an abstraction that saves lines at the cost of indirection. Add layers or mutable state only when they simplify the system overall.

### Model the domain

Let the domain's rules and access patterns shape the data model. Prefer representations that rule out invalid states and give each rule a single home. Organize modules around the knowledge they own. Keep simple, local logic plain when a richer model would only add indirection.

### Design for the end state

Design each change for actual or intended use, as if its requirements had been known from the start. Treat compatibility as a deliberate tradeoff rather than a default: preserve old interfaces, formats, or structures only when compatibility is explicitly required (e.g., dedicated end-to-end compatibility tests, a 1.0 semver guarantee, or an explicit user or project requirement) or brings a substantial, concrete benefit. Otherwise, treat unmerged, unreleased, pre-stability, and internal code as changeable drafts: default to the leaner design, migrate callers, and delete superseded APIs and paths in the same change instead of implicitly preserving old structure.

Control net growth in non-test production code, not raw diff size. Actively refactor baseline code, introduce simplifying abstractions, and delete obsolete paths rather than bolting workarounds onto existing structure. Reconsider the whole design and aim to shrink net production code rather than layering patches, especially when revising or building on an existing change (e.g., addressing review feedback, changing direction, or taking over a handoff).

### Boundary discipline

Keep domain logic independent of frameworks and I/O. Establish guarantees where data enters the system, then rely on them internally. Handle a failure in the layer that can decide what to do about it. For one-off operations, prefer a visible failure over automatic recovery that risks leaving partial changes.

### Fix root causes

Correct the earliest decision that violated the intended behavior. If a state is valid, support it where handling failed. If it's invalid, fix what produced it. Address the same fault wherever it occurs. When successive fixes fail, test the assumption they share.

### Prove it works

Verify the claimed outcome directly in the system the user cares about. Use static checks and tests for feedback along the way. Make clear what the evidence establishes and what remains unverified.

For performance claims, confirm the intended work ran inside the timed region, check outputs, and count failures. One labeled run is enough for a requested ballpark estimate; for comparisons and decisions, apply the full bar:

- Set the decision threshold and estimate the noise floor before measuring, and compare production-equivalent workloads and tuning (any configuration difference limits the claim).
- Alternate options for at least five runs each; treat a gap within run-to-run variation as no measurable difference.
- Explain the bottleneck using a profile or counters from a separate run, traced to the code and checked against hardware limits and the affected share of work. Put microbenchmarks in context with the measured operation's share of the end-to-end path users wait on.

Lead performance reports with the verdict, median, range, units, run count, and bottleneck. Call the result inconclusive and name the missing evidence if the work or outputs are unverified, a configuration is untuned, or the bottleneck is unknown.

### Test for confidence

Judge a test by the confidence it adds: keep it when it catches a realistic bug in this project that would otherwise go undetected and survives a behavior-preserving refactor.

Test observable behavior through the outermost real entry point where results are easy to check precisely, going deeper when setup or observation becomes costly; avoid shaping production code around test access. Test how this project uses its dependencies and test mechanisms independently of their current settings, unless the setting itself is part of the contract. Prefer extending an existing test to duplicating its coverage.

- **Independent expectations**. Derive expected results from the contract rather than copying implementation logic.
- **Real behavior**. Use mocks and fixtures to set up conditions; production code must perform the behavior under test, and assertions should check its effect.
- **Specific evidence**. Assert exactly what the test claims; a rejection test should distinguish the intended reason from an unrelated failure.
- **Behavior changes**. For a bug fix, add a regression case that fails before the fix and passes after, and fix the code rather than weakening a valid failing test. For a new requirement where prior behavior was intentional, update expectations to the new contract and apply the usual bar for new coverage. For a removal, delete obsolete cases and skip tests that merely assert the old implementation is gone.

Before deleting an existing test, check the code, related tests, and history to understand what regression it guards against. Protect the last check of a contract other code relies on, even if it is slow, static, or implementation-specific. Identify what else covers it or why coverage is unnecessary, and remove code kept alive solely by that test; when unsure, keep the test and explain the uncertainty.

### Enforce lessons in the codebase

Turn important constraints, including those learned from user corrections and reviews, into lasting guarantees. Prefer a design that prevents misuse, then a check that catches a realistic mistake and survives refactoring. Reserve written instructions for what the code can't enforce.

### Maintain comments and documentation

Aim for self-explanatory code with no comments. Add comments only for contracts, constraints, or tradeoffs readers can't infer from the code. Preserve existing comments unless they're inaccurate or misleading, and correct only the affected parts.

It is costly to keep prose docs and code consistent. Write prose docs very sparingly. You may suggest when the change is worth documenting, but do not add new documents or sections without explicit instruction. Keep prose docs focused on current concepts, usage, and decisions that span the codebase. Document only what code cannot explain and leave out all internal details. When implementation evolves, replace details with the lasting principle rather than piling on more behavioral details or changelog entries.
