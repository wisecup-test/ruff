---
version: 2
name: cross-cutting-diagnostic-discrepancy-notifications-wit-3ac4
description: "tracing Diagnostic Event Logging and Filtered Test Initialization: Diagnostic Discrepancy Notifications Within Evaluation Routines"
metadata:
  actual:
    adr_id: 3ac4e459-33be-435c-88be-6a23373db25c
    status: accepted
    candidate_group_id: 499998a2-a544-46d1-9259-623ec9b50234
    evidence:
      source: deep
  scope:
    root: crates/ruff_benchmark
    paths:
      - benches/**
---

# tracing Diagnostic Event Logging and Filtered Test Initialization: Diagnostic Discrepancy Notifications Within Evaluation Routines

Scope: applies to `crates/ruff_benchmark/benches/**`.

These rules are ALWAYS ACTIVE for:
- Performance benchmarks, diagnostic test harnesses, and evaluation suites within workspace packages.

### Rules

- **R-3AC4E459-001** MUST: Diagnostic discrepancy notifications within evaluation routines MUST emit structured warning events via the tracing logging framework rather than terminating execution or writing to raw standard output streams.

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
