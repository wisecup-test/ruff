---
version: 2
name: cross-cutting-test-suites-benchmarking-harnesses-use-23ae
description: "Adoption of itertools for Iterator Transformations and Combinators: Test Suites Benchmarking Harnesses Use Itertools"
metadata:
  actual:
    adr_id: 23ae5d4a-388b-4b8d-b29c-260febb27ce3
    status: accepted
    candidate_group_id: 8e530b19-6ab3-45a8-a000-9de7cd02bca4
    evidence:
      source: deep
  scope:
    root: crates/ruff_workspace
    paths:
      - src/**
---

# Adoption of itertools for Iterator Transformations and Combinators: Test Suites Benchmarking Harnesses Use Itertools

Scope: applies to `crates/ruff_workspace/src/**`.

These rules are ALWAYS ACTIVE for:
- Workspace data structures, configuration parsing routines, and path resolution pipelines requiring non-trivial collection manipulation
- Internal modules performing multi-element sequencing, sorting, or grouping operations

### Rules

- **R-23AE5D4A-001** MAY: Test suites and benchmarking harnesses MAY use Itertools combinators to format, sort, and validate expected sequence outcomes against operational results.

### Verify

- Discover the workspace build and test execution script from the repository manifest and execute the test suite covering collection transformations.
- Inspect the project configuration to identify and run the static analysis and linting verification suite.

**Accept when:**

- All unit and integration tests executing collection manipulation pipelines pass without errors or regressions.
- Static analysis checks verify that the Itertools trait is imported and utilized in compliance with workspace dependency policies.

<enforcement>
Claude Code MUST NOT skip or defer verification.
- Verified by: Automated continuous integration checks executing workspace compilation and unit tests.
- Verified by: Peer code review evaluating sequence transformation ergonomics and appropriate combinator usage.
- Violation handling: Code review rejection for ad-hoc reinvented combinators or redundant intermediate allocations where established combinators apply.
- Violation handling: Build failures if unresolved dependency references or version mismatches occur.
- Exception process: Submit an architectural review request with benchmark results demonstrating performance necessity before implementing custom iterator accumulators.
</enforcement>
