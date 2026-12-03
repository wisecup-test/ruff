---
version: 2
name: cross-cutting-borrow-cow-source-code-normalization-a7b3
description: "Clone-on-Write String Transformation with std::borrow::Cow: Source Code Normalization Formatting Routines That"
metadata:
  actual:
    adr_id: a7b3d21d-2b7f-4dbc-899a-1688605173db
    status: accepted
    candidate_group_id: 54d0d2c2-9549-4895-bed9-e4b49b94bc41
    evidence:
      source: deep
  scope:
    root: crates/ruff_python_formatter
    paths:
      - src/**
---

# Clone-on-Write String Transformation with std::borrow::Cow: Source Code Normalization Formatting Routines That

Scope: applies to `crates/ruff_python_formatter/src/**`.

These rules are ALWAYS ACTIVE for:
- Formatting, normalization, and verbatim token extraction routines that inspect or conditionally modify source text slices.

### Rules

- **R-A7B3D21D-001** MUST: Source code normalization and formatting routines that conditionally modify input slices MUST adopt std::borrow::Cow to return borrowed references when content is unmodified and owned instances only when transformations occur.

### Verify

- Discover the workspace build and test execution configuration from the project repository and execute the formatting test suite.
- Run the project static analysis and linting verification commands discovered from the repository configuration to ensure lifetime and borrow correctness.

**Accept when:**

- All unit and integration tests for string normalization, literal processing, and comment formatting pass without allocation regressions.
- Static analysis and code review verify that transformation interfaces return borrowed references when input slices are unmodified.

<enforcement>
Claude Code MUST NOT skip or defer verification.
- Verified by: Automated test execution across the workspace test suite in continuous integration.
- Verified by: Peer review during pull requests to verify that transformation functions preserve borrowed variants when inputs remain unmodified.
- Violation handling: Pull requests introducing unconditional owned string allocation where clone-on-write is feasible are blocked during code review.
- Violation handling: Formatting regressions identified through performance profiling trigger refactoring back to clone-on-write abstractions.
- Exception process: Submit an architectural review request detailing why clone-on-write semantics cannot be maintained for a specific transformation routine.
- Exception process: Obtain approval from the formatting infrastructure maintainers before introducing unconditional heap allocations.
</enforcement>
