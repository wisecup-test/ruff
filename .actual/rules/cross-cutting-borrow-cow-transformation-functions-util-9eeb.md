---
version: 2
name: cross-cutting-borrow-cow-transformation-functions-util-9eeb
description: "Clone-on-Write String Transformation with std::borrow::Cow: Transformation Functions Utilizing Std Borrow Cow"
metadata:
  actual:
    adr_id: 9eeb30d7-d26c-47c9-95ac-7ae668526dfd
    status: accepted
    candidate_group_id: 54d0d2c2-9549-4895-bed9-e4b49b94bc41
    evidence:
      source: deep
  scope:
    root: crates/ruff_python_formatter
    paths:
      - src/**
---

# Clone-on-Write String Transformation with std::borrow::Cow: Transformation Functions Utilizing Std Borrow Cow

Scope: applies to `crates/ruff_python_formatter/src/**`.

These rules are ALWAYS ACTIVE for:
- Formatting, normalization, and verbatim token extraction routines that inspect or conditionally modify source text slices.

### Rules

- **R-9EEB30D7-001** MUST: Transformation functions utilizing std::borrow::Cow MUST return the borrowed variant whenever the output text is byte-for-byte identical to the input slice.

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
