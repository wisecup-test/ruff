---
version: 2
name: cross-cutting-developers-explicitly-configure-worker-t-4507
description: "Adoption of Rayon ThreadPoolBuilder for Explicit Thread Pool Configuration: Developers Explicitly Configure Worker Thread Counts"
metadata:
  actual:
    adr_id: 4507528d-63fe-4e72-b2e4-a5daea7b4648
    status: accepted
    candidate_group_id: 7e3b0191-13a4-4548-ab7b-c1a8f5908acd
    evidence:
      source: deep
  scope:
    root: crates/ruff_benchmark
    paths:
      - benches/**
---

# Adoption of Rayon ThreadPoolBuilder for Explicit Thread Pool Configuration: Developers Explicitly Configure Worker Thread Counts

Scope: applies to `crates/ruff_benchmark/benches/**`.

These rules are ALWAYS ACTIVE for:
- Execution harnesses, benchmark suites, and performance profiling modules executing concurrent or parallel workloads

### Rules

- **R-4507528D-001** SHOULD: Developers SHOULD explicitly configure worker thread counts and thread pool parameters on rayon::ThreadPoolBuilder prior to launching parallel execution workloads.

### Verify

- Discover the workspace build tool and execute the benchmark test harness to verify thread pool initialization succeeds without panics
- Execute repository static analysis and linting checks defined in workspace manifests to validate thread pool usage conforms to concurrency guidelines

**Accept when:**

- Benchmark and concurrency test suites run to completion with explicit thread pool initialization passing all assertions
- Repository static checks and build routines pass cleanly with zero compiler warnings or thread pool construction errors

<enforcement>
Claude Code MUST NOT skip or defer verification.
- Verified by: Continuous integration automated check pipelines executing benchmark and test suites
- Verified by: Peer code review auditing parallel execution constructs and thread pool initialization patterns
- Violation handling: Pull requests introducing unconstrained global parallelism or failing benchmark harnesses are blocked from merging
- Violation handling: Static analysis and test failures flag unconfigured thread pool invocations for remediation
- Exception process: Engineering team review and architectural sign-off required for workloads strictly necessitating global thread pool mutation
</enforcement>
