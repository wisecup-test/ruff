---
version: 2
name: cross-cutting-execution-harnesses-not-mutate-shared-3299
description: "Adoption of Rayon ThreadPoolBuilder for Explicit Thread Pool Configuration: Execution Harnesses Not Mutate Shared Global"
metadata:
  actual:
    adr_id: 3299298a-23f3-483f-8a46-567ebee37ddb
    status: accepted
    candidate_group_id: 7e3b0191-13a4-4548-ab7b-c1a8f5908acd
    evidence:
      source: deep
  scope:
    root: crates/ruff_benchmark
    paths:
      - benches/**
---

# Adoption of Rayon ThreadPoolBuilder for Explicit Thread Pool Configuration: Execution Harnesses Not Mutate Shared Global

Scope: applies to `crates/ruff_benchmark/benches/**`.

These rules are ALWAYS ACTIVE for:
- Execution harnesses, benchmark suites, and performance profiling modules executing concurrent or parallel workloads

### Rules

- **R-3299298A-001** MUST_NOT: Execution harnesses MUST NOT mutate shared global thread pool state when isolated thread pool execution is required.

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
