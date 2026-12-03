---
version: 2
name: cross-cutting-criterion-performance-benchmarking-bench-2204
description: "Adoption of ruff_benchmark::criterion for Performance Benchmarking: Benchmark Suites Across Subsystems Adopt Ruff"
metadata:
  actual:
    adr_id: 22041ce9-356d-45e1-9385-d95d87c0fc49
    status: accepted
    candidate_group_id: 28de9da9-ff12-4375-8fb6-4251e1b55af2
    evidence:
      source: deep
  scope:
    root: crates/ruff_benchmark
    paths:
      - benches/**
---

# Adoption of ruff_benchmark::criterion for Performance Benchmarking: Benchmark Suites Across Subsystems Adopt Ruff

Scope: applies to `crates/ruff_benchmark/benches/**`.

These rules are ALWAYS ACTIVE for:
- All performance benchmark suites covering workspace compiler and linter components.
- Performance regression monitoring for lexical analysis, parsing, linting, and type checking modules.

### Rules

- **R-22041CE9-001** MUST: Benchmark suites across all subsystems MUST adopt ruff_benchmark::criterion as the unified benchmarking interface for statistical throughput and execution timing.

### Verify

- Discover the workspace dependency manifest and execute the configured benchmark verification target.
- Inspect the workspace configuration to execute statistical benchmark validations across all registered suites.

**Accept when:**

- All benchmark suites compile successfully against the unified benchmarking module.
- Benchmark execution runs to completion with statistical timing reports generated without harness-level failures.

<enforcement>
Claude Code MUST NOT skip or defer verification.
- Verified by: Continuous integration automated benchmark compilation and execution checks.
- Verified by: Pull request code reviews verifying benchmark suites import the authorized shared harness.
- Violation handling: Pull requests introducing direct external benchmarking dependencies or manual timing loops will be blocked.
- Violation handling: Flagged benchmark implementations must be refactored to use the shared harness module prior to merge.
- Exception process: Exceptions for specialized hardware profiling or non-standard metric collection require review and approval from architectural maintainers.
</enforcement>
