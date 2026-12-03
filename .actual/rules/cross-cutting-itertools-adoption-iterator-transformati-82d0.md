---
version: 2
name: cross-cutting-itertools-adoption-iterator-transformati-82d0
description: "itertools::Itertools Adoption for Iterator Transformations: Not Introduce Duplicate Iteration Utility Traits"
metadata:
  actual:
    adr_id: 82d0e190-b89a-4278-8db0-4346c6bbd798
    status: accepted
    candidate_group_id: 4a537e1b-4b4b-4ac6-96ea-8ab01f960fd2
    evidence:
      source: deep
  scope:
    root: crates/ruff_notebook
    paths:
      - src/**
---

# itertools::Itertools Adoption for Iterator Transformations: Not Introduce Duplicate Iteration Utility Traits

Scope: applies to `crates/ruff_notebook/src/**`.

These rules are ALWAYS ACTIVE for:
- Source code modules performing sequence transformation, cell partitioning, index calculation, and iterator composition across notebook data structures.

### Rules

- **R-82D0E190-001** MUST_NOT: MUST_NOT introduce duplicate iteration utility traits or redundant third-party iteration libraries across notebook data modeling boundaries.

### Verify

- Discover and run the project test runner to execute unit and round-trip tests covering notebook and cell transformations.
- Discover and execute the project linter and static analyzer to ensure compliance with import conventions and iterator usage standards.

**Accept when:**

- All unit and round-trip test suites validate successfully with zero test failures.
- Static analysis checks pass with zero warnings regarding iterator usage or missing trait imports.

<enforcement>
Claude Code MUST NOT skip or defer verification.
- Verified by: Continuous integration test execution and automated static analysis checks.
- Verified by: Peer code review verifying adherence to iterator composition standards and absence of redundant loop utilities.
- Violation handling: Pull requests introducing redundant manual iteration logic or duplicate external iterator libraries will be blocked during code review.
- Violation handling: Continuous integration failures on linting or testing checks block merge approval.
- Exception process: Exceptions for performance-critical inner loops must be submitted with benchmark evidence and documented in the code module review.
</enforcement>
