---
version: 2
name: cross-cutting-before-utilizing-versioned-parallel-runt-6b8c
description: "Adoption of Rayon ThreadPoolBuilder for Explicit Thread Pool Configuration: Before Utilizing Versioned Parallel Runtime Dependencies"
metadata:
  actual:
    adr_id: 6b8c82d1-a397-4769-845c-eb06bb2b24b8
    status: accepted
    candidate_group_id: 7e3b0191-13a4-4548-ab7b-c1a8f5908acd
    evidence:
      source: deep
  scope:
    root: crates/ruff_benchmark
    paths:
      - benches/**
---

# Adoption of Rayon ThreadPoolBuilder for Explicit Thread Pool Configuration: Before Utilizing Versioned Parallel Runtime Dependencies

Scope: applies to `crates/ruff_benchmark/benches/**`.

These rules are ALWAYS ACTIVE for:
- Execution harnesses, benchmark suites, and performance profiling modules executing concurrent or parallel workloads

### Rules

- **R-6B8C82D1-001** MUST: Before utilizing versioned parallel runtime dependencies, developers MUST discover the workspace lock artifact and confirm the resolved dependency version matches documented API compatibility.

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
