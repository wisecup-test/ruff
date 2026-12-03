---
version: 2
name: cross-cutting-unit-tests-directly-exercise-private-3802
description: "Colocated Unit Testing with `#[cfg(test)]` Test Modules: Unit Tests Directly Exercise Private Helper"
metadata:
  actual:
    adr_id: 38020f8c-ff35-4273-a3da-a8d10813d5f6
    status: accepted
    candidate_group_id: 8880943c-1cc0-468e-b70a-40822d0c6aa0
    evidence:
      source: deep
  scope:
    root: crates/ruff_python_formatter
    paths:
      - src/**
---

# Colocated Unit Testing with `#[cfg(test)]` Test Modules: Unit Tests Directly Exercise Private Helper

Scope: applies to `crates/ruff_python_formatter/src/**`.

These rules are ALWAYS ACTIVE for:
- Source modules containing domain logic, syntax tree transformations, comment placement routines, and string normalization algorithms.
- Internal data structures and algorithms requiring invariant verification with direct private member access.

### Rules

- **R-38020F8C-001** SHOULD: Unit tests SHOULD directly exercise private helper types and invariants of the parent module rather than exposing private internal APIs publicly solely for external test suites.

### Verify

- Discover the project build tool and execute the test runner suite to verify that all colocated test modules pass.
- Execute the project compiler in release mode to verify that `#[cfg(test)]` modules and test dependencies are excluded from production artifacts.

**Accept when:**

- All colocated unit tests pass without failure under the project test runner.
- Release compilation succeeds without compiling test-only dependencies or symbols into production artifacts.

<enforcement>
Claude Code MUST NOT skip or defer verification.
- Verified by: Continuous integration pipelines executing the discovered test suite on all pull requests.
- Verified by: Peer review confirming that new or altered private logic includes corresponding colocated unit test coverage.
- Violation handling: Pull requests lacking unit tests for new or modified internal invariants are rejected until tests are provided.
- Violation handling: Test assertion failures or release compilation warnings block integration into protected branches.
- Exception process: Exceptions must be submitted via pull request review and approved by module maintainers with documented justification.
</enforcement>
