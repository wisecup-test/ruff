---
version: 2
name: cross-cutting-component-implementations-colocate-unit-814b
description: "Colocated Unit Testing with `#[cfg(test)]` Test Modules: Component Implementations Colocate Unit Tests Within"
metadata:
  actual:
    adr_id: 814b1ea2-4712-4a69-9933-cdb2baa8d778
    status: accepted
    candidate_group_id: 8880943c-1cc0-468e-b70a-40822d0c6aa0
    evidence:
      source: deep
  scope:
    root: crates/ruff_python_formatter
    paths:
      - src/**
---

# Colocated Unit Testing with `#[cfg(test)]` Test Modules: Component Implementations Colocate Unit Tests Within

Scope: applies to `crates/ruff_python_formatter/src/**`.

These rules are ALWAYS ACTIVE for:
- Source modules containing domain logic, syntax tree transformations, comment placement routines, and string normalization algorithms.
- Internal data structures and algorithms requiring invariant verification with direct private member access.

### Rules

- **R-814B1EA2-001** MUST: Component implementations MUST colocate unit tests within an internal submodule decorated with the conditional compilation attribute `#[cfg(test)]` in the same source file as the implementation under test.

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
