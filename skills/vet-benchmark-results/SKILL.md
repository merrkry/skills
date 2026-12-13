---
name: vet-benchmark-results
description: Evidence required for performance claims. Use when running benchmarks or reporting measured performance.
---

# Vet Benchmark Results

Judge a measurement by the claim it can support. Always confirm the intended work ran inside the timed region, check the outputs, and count failures. For a requested ballpark estimate, one run labeled as such is enough. Use the full standard for decisions and comparisons.

## Comparisons and decisions

- Decide what result would change the decision and estimate the noise floor before measuring.
- Compare each option as it would run in production, with equivalent workloads and tuning. A difference in configuration limits the claim to those configurations.
- Alternate options for at least five runs each. Treat a gap within run-to-run variation as no measurable difference.
- Explain what limits performance with a profile or counters from a separate run. Trace the bottleneck to the code and check that the result fits the limits of the hardware and the share of work affected.
- Put microbenchmarks in context by measuring the end-to-end path users wait on. Report the measured operation's share of that time.

## Verdict

Lead with the verdict and give the median, range, units, run count, and bottleneck. Call the result inconclusive if the work or outputs are unverified, a configuration is untuned, or the bottleneck is unknown. Name the missing evidence.
