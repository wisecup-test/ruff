---
version: 2
name: cross-cutting-borrow-cow-formatting-normalization-rout-bf5f
description: "Clone-on-Write String Transformation with std::borrow::Cow: Formatting Normalization Routines Not Allocate Owned"
metadata:
  actual:
    adr_id: bf5f726a-0ec7-4d1d-8e59-9ae3414ceb3e
    status: accepted
    candidate_group_id: 54d0d2c2-9549-4895-bed9-e4b49b94bc41
    evidence:
      source: deep
  scope:
    root: crates/ruff_python_formatter
    paths:
      - src/**
---

# Clone-on-Write String Transformation with std::borrow::Cow: Formatting Normalization Routines Not Allocate Owned

Scope: applies to `crates/ruff_python_formatter/src/**`.

These rules are ALWAYS ACTIVE for:
- Formatting, normalization, and verbatim token extraction routines that inspect or conditionally modify source text slices.

### Rules

- **R-BF5F726A-001** SHOULD_NOT: Formatting and normalization routines SHOULD_NOT allocate owned string instances unconditionally prior to verifying that modifications are required.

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
