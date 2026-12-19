---
name: rewrite-for-delivery
description: Extract design lessons from an existing implementation, optimization, or prototype and rewrite it into a clean, delivery-ready change. Use when taking over or redoing a prior attempt (from another model, thread, PR, or messy branch) to match its goal with a cleaner design.
---

# Rewrite for Delivery

Treat the prior version as a proof of concept and reference for what works, not as a blueprint to preserve or patch incrementally. Keep the prior version traceable (e.g., via its commit, branch, or a backup) for comparison alongside the original baseline, prefer rebuilding from the clean baseline rather than layering fixes onto a bloated diff, and carry over only what holds up.

If asked to dispatch the rewrite, have the recipient load `/rewrite-for-delivery` and point it to the baseline, prior version, and source discussion (e.g., thread ID or PR) rather than repeating this skill or prescribing the new design.

## Verify against the original goal

- **Trust objective outputs, not claims**. Inspect the prior version's tests and benchmarks before accepting its conclusions or analysis; fix measurement gaps (such as narrow happy paths, missing control cases, or weak assertions) when they invalidate what is being verified. For broad performance work, consider landing the audited benchmark suite first in a standalone PR.
- **Compare against baseline and prior version**. Verify the rewrite on the original goal and any target metrics. Re-run the baseline or prior version when the harness, workload, or environment changed, or when needed measurements are missing. You must not claim parity without checking against both; report any unverified gap explicitly.
- **Decide and document tradeoffs**. You must not silently drop a core goal or baseline invariant during cleanup. When a simpler design gives up part of the prior version's gain, decide and implement it yourself, quantify the gap, and report the decision, what changed, the tradeoff, and the alternatives.

## Redesign from lessons and ablate

- **Eliminate rework hotspots and latent hazards**. Use the prior diff, discussion, and review history to find where bugs, edge-case patches, or review rounds clustered, and inspect the design independently for latent hazards that have not surfaced yet. Redesign those areas systematically to eliminate both classes of problems rather than patching symptoms.
- **Ablate experimental additions**. Test or prove whether each optimization, special case, fallback, tuning constant, or extra dependency from the prior version earns its complexity against the goal. Drop exploratory scaffolding and experiment-only shims, simplify bloated prototype test harnesses without losing real regression coverage, and document surviving non-obvious constants.
- **Split multi-concern prototypes**. When an exploratory attempt bundles unrelated concerns, deliver them as clean, scoped commits or PRs instead of shipping the raw fixup history. Defer non-blocking tradeoffs to the report or a follow-up issue rather than expanding scope.

## Report

Summarize:

- Goal and metric comparison across baseline, prior version, and rewrite (including any unverified gap).
- Decisions made, what changed, tradeoffs accepted, and alternatives considered (especially where simplification gives up part of the prior version's gain).
- Structural lessons applied and the rework hotspots or latent hazards they eliminated.
- Experimental additions, scaffolding, or dependencies ablated or simplified.
- Deferred follow-ups, remaining risks, or doc and contract changes needing a decision.
