---
version: 2
name: cross-cutting-tests-validating-complex-structured-inte-50f7
description: "Colocated Unit Testing with `#[cfg(test)]` Test Modules: Tests Validating Complex Structured Intermediate Representations"
metadata:
  actual:
    adr_id: 50f73ef1-1946-4953-8ce8-d2a660718fc2
    status: accepted
    candidate_group_id: 8880943c-1cc0-468e-b70a-40822d0c6aa0
    evidence:
      source: deep
  scope:
    root: crates/ruff_python_formatter
    paths:
      - src/**
---

# Colocated Unit Testing with `#[cfg(test)]` Test Modules: Tests Validating Complex Structured Intermediate Representations

Scope: applies to `crates/ruff_python_formatter/src/**`.

These rules are ALWAYS ACTIVE for:
- Source modules containing domain logic, syntax tree transformations, comment placement routines, and string normalization algorithms.
- Internal data structures and algorithms requiring invariant verification with direct private member access.

### Rules

- **R-50F73EF1-001** SHOULD: Tests validating complex structured intermediate representations SHOULD utilize snapshot assertions to detect regression in structured diagnostics.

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
