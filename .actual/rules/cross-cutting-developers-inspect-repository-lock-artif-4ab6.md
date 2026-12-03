---
version: 2
name: cross-cutting-developers-inspect-repository-lock-artif-4ab6
description: "Adoption of itertools for Iterator Transformations and Combinators: Developers Inspect Repository Lock Artifact Verify"
metadata:
  actual:
    adr_id: 4ab6f7b6-797c-452c-b403-b63f8cfe122a
    status: accepted
    candidate_group_id: 8e530b19-6ab3-45a8-a000-9de7cd02bca4
    evidence:
      source: deep
  scope:
    root: crates/ruff_workspace
    paths:
      - src/**
---

# Adoption of itertools for Iterator Transformations and Combinators: Developers Inspect Repository Lock Artifact Verify

Scope: applies to `crates/ruff_workspace/src/**`.

These rules are ALWAYS ACTIVE for:
- Workspace data structures, configuration parsing routines, and path resolution pipelines requiring non-trivial collection manipulation
- Internal modules performing multi-element sequencing, sorting, or grouping operations

### Rules

- **R-4AB6F7B6-001** MUST: Developers MUST inspect the repository lock artifact and verify the exact resolved version of the itertools dependency prior to introducing new iterator extension combinators.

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
