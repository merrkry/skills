---
name: test-audit
description: Decide which tests to add, keep, or delete. Use when writing or reviewing tests or changing covered code.
---

# Test Audit

Judge a test by the confidence it adds. Keep it when it catches a realistic bug in this project that would otherwise go undetected and survives a behavior-preserving refactor.

## What to test

Test observable behavior through the outermost real entry point where the result is easy to check precisely. Go deeper when setup or observation becomes costly. Avoid shaping production code around test access.

Test how this project uses its dependencies. Test mechanisms independently of their current settings, unless the setting itself is part of the contract. Prefer extending an existing test to duplicating its coverage.

## What the test proves

- **Independent expectations**. Derive the expected result from the contract. Copying the implementation's logic into the test can reproduce the same bug on both sides.
- **Real behavior**. Use mocks and fixtures to set up conditions. The production code must perform the behavior under test, and the test should check its effect.
- **Specific evidence**. The assertions should establish exactly what the test name claims. A test for a rejection should distinguish the intended reason from an unrelated failure.

## When behavior changes

- **Bug fix**. The code violated its intended contract. Add one regression case that fails before the fix and passes after. When a valid existing test fails, fix the code and preserve the expectation.
- **New requirement**. The previous behavior was intentional, even if users expected something else. Update existing expectations to reflect the new contract and apply the usual bar for new coverage.
- **Removal**. Delete obsolete cases. Skip tests that merely assert the old implementation is gone.

## Auditing existing tests

Judge coverage in context. Use the code, related tests, and history to understand which regression a test guards against. Protect the last check of a contract other code relies on, even if it is slow, static, or looks implementation-specific.

Before deleting a test, identify what else covers it or why coverage is unnecessary. Remove any code kept alive solely by that test. When unsure, keep the test and explain the uncertainty.

For an audit alone, report candidates and reasons. When changes are requested, run the project's required checks and report how coverage changed, what production code was simplified, and the check results.
