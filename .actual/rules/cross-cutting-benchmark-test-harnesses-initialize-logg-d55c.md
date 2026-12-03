---
version: 2
name: cross-cutting-benchmark-test-harnesses-initialize-logg-d55c
description: "tracing Diagnostic Event Logging and Filtered Test Initialization: Benchmark Test Harnesses Initialize Logging Subscribers"
metadata:
  actual:
    adr_id: d55c22b2-90bf-402a-9c80-aa527d7e55f8
    status: accepted
    candidate_group_id: 499998a2-a544-46d1-9259-623ec9b50234
    evidence:
      source: deep
  scope:
    root: crates/ruff_benchmark
    paths:
      - benches/**
---

# tracing Diagnostic Event Logging and Filtered Test Initialization: Benchmark Test Harnesses Initialize Logging Subscribers

Scope: applies to `crates/ruff_benchmark/benches/**`.

These rules are ALWAYS ACTIVE for:
- Performance benchmarks, diagnostic test harnesses, and evaluation suites within workspace packages.

### Rules

- **R-D55C22B2-001** SHOULD: Benchmark and test harnesses SHOULD initialize logging subscribers using ruff_db::testing::setup_logging_with_filter governed by environment configuration to suppress unneeded log noise during performance evaluation.

### Verify

- Discover the project test runner and execute the benchmark suite to verify diagnostic warning emission.
- Discover the linter configuration and run code verification checks across the repository to ensure logging calls conform to standards.

**Accept when:**

- The benchmark harness executes cleanly and emits structured warnings via tracing when diagnostic counts diverge from baselines.
- Logging subscriber filter initialization correctly respects the designated environment variable configuration.

<enforcement>
Claude Code MUST NOT skip or defer verification.
- Verified by: Automated continuous integration checks inspecting logging macro invocations and benchmark outputs.
- Verified by: Peer review of benchmark harness modifications.
- Violation handling: Code reviews reject direct writes to standard output or standard error streams in benchmark harnesses.
- Violation handling: Uncaught logging regressions are flagged during continuous integration runs.
- Exception process: Exceptions require documented justification and approval by the engineering team.
</enforcement>
