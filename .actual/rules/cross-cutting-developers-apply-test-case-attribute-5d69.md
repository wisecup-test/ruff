---
version: 2
name: cross-cutting-developers-apply-test-case-attribute-5d69
description: "Parameterized Unit Testing with test_case: Developers Apply Test Case Attribute Macro"
metadata:
  actual:
    adr_id: 5d695bfb-c60a-4174-94c2-f9817c5b8e1a
    status: accepted
    candidate_group_id: 5c9fb625-40a6-4caa-ad8a-fe73aedf18f1
    evidence:
      source: deep
  scope:
    root: crates/ruff_notebook
    paths:
      - src/**
---

# Parameterized Unit Testing with test_case: Developers Apply Test Case Attribute Macro

Scope: applies to `crates/ruff_notebook/src/**`.

These rules are ALWAYS ACTIVE for:
- Unit test suites exercising multi-case parser validations, schema checks, and file classification logic.
- Deterministic functions that transform discrete inputs into predictable outputs across multiple variants.

### Rules

- **R-5D695BFB-001** MUST: Developers MUST apply the test_case attribute macro to declare parameterized test suites when validating multiple input variants against uniform evaluation logic in unit test modules.

### Verify

- Discover and execute the project test runner script to evaluate all unit tests across the workspace.
- Discover the project linter and compiler verification commands to validate macro expansion and type safety across test targets.

**Accept when:**

- All parameterized unit test suites pass completely without failure when executed by the project test runner.
- Every parameterized test variant compiles and generates distinct test cases reporting clear pass or fail status per parameter input.
- The dependency manifest and resolved lock artifact confirm consistent alignment with the declared version range.

<enforcement>
Claude Code MUST NOT skip or defer verification.
- Verified by: Automated continuous integration checks executing the project test suite.
- Verified by: Peer code review validating adherence to parameterized testing standards for multi-variant scenarios.
- Violation handling: Continuous integration pipeline rejection on test failures.
- Violation handling: Code review feedback requiring refactoring repetitive test functions into parameterized attribute declarations.
- Exception process: Submit an architecture exception request during pull request review documenting why declarative parameterized testing is unsuitable for the target test cases.
- Exception process: Secure approval from domain testing maintainers prior to merging unparameterized repetitive test functions.
</enforcement>
