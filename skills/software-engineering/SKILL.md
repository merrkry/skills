---
name: software-engineering
description: Engineering principles and task-specific skills. Use for any software engineering task.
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

Design each change as if its requirements had been known from the start. Default to the leaner design, even if it means breaking compatibility or deleting large amounts of existing code. Take a more conservative approach only for a substantial, concrete benefit or an explicit user or project requirement.

Treat unmerged work as a draft. After feedback or a change of direction, reconsider the whole design. Look for what you can remove before adding mechanisms. Design for actual or intended use.

When replacing an internal API with no external users, migrate all callers and delete the old API in the same change unless compatibility is explicitly required.

### Boundary discipline

Keep domain logic independent of frameworks and I/O. Establish guarantees where data enters the system, then rely on them internally. Handle a failure in the layer that can decide what to do about it. For one-off operations, prefer a visible failure over automatic recovery that risks leaving partial changes.

### Fix root causes

Correct the earliest decision that violated the intended behavior. If a state is valid, support it where handling failed. If it's invalid, fix what produced it. Address the same fault wherever it occurs. When successive fixes fail, test the assumption they share.

### Prove it works

Verify the claimed outcome directly in the system the user cares about. Use static checks and tests for feedback along the way. Make clear what the evidence establishes and what remains unverified.

### Enforce lessons in the codebase

Turn important constraints, including those learned from user corrections and reviews, into lasting guarantees. Prefer a design that prevents misuse, then a check that catches a realistic mistake and survives refactoring. Reserve written instructions for what the code can't enforce.

### Maintain comments and documentation

Aim for self-explanatory code that needs no comments. Add comments only for contracts, constraints, or tradeoffs readers can't infer from the code. Preserve existing comments unless they're inaccurate or misleading, and correct only the affected parts.

Keep prose docs focused on current concepts, usage, and decisions that span the codebase. When implementation details drift but the design holds, replace those details with the lasting principle. Give each fact one home per audience.

## Specific tasks

Load the skills that match the task.

- `/test-audit` for tests and changes to covered code
- `/writing-agent-docs` for project docs, skills, and agent briefs
- `/vet-benchmark-results` for performance measurements
- `/babysit-pr` for seeing a PR through CI and review
- `/handle-automated-review` for bot or agent findings
- `/contributing-upstream` for submissions to projects we don't own
