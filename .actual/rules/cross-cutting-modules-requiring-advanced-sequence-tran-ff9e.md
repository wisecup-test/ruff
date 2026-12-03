---
version: 2
name: cross-cutting-modules-requiring-advanced-sequence-tran-ff9e
description: "Adoption of itertools for Iterator Transformations and Combinators: Modules Requiring Advanced Sequence Transformations Multi"
metadata:
  actual:
    adr_id: ff9ebb76-3e7d-4bda-b247-1086d3028ffc
    status: accepted
    candidate_group_id: 8e530b19-6ab3-45a8-a000-9de7cd02bca4
    evidence:
      source: deep
  scope:
    root: crates/ruff_workspace
    paths:
      - src/**
---

# Adoption of itertools for Iterator Transformations and Combinators: Modules Requiring Advanced Sequence Transformations Multi

Scope: applies to `crates/ruff_workspace/src/**`.

These rules are ALWAYS ACTIVE for:
- Workspace data structures, configuration parsing routines, and path resolution pipelines requiring non-trivial collection manipulation
- Internal modules performing multi-element sequencing, sorting, or grouping operations

### Rules

- **R-FF9EBB76-001** MUST: Modules requiring advanced sequence transformations, multi-stage sorting, or stream grouping beyond standard iterator primitives MUST adopt the itertools library rather than implementing ad-hoc collection accumulators.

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
