---
version: 2
name: cross-cutting-before-implementing-modifying-parser-spe-97b8
description: "ruff_python_literal Colocated Unit Testing Strategy: Before Implementing Modifying Parser Specifications That"
metadata:
  actual:
    adr_id: 97b886a6-cb4f-4fab-96d9-f08f77115b33
    status: accepted
    candidate_group_id: e2a07b50-fab2-485b-801f-78b7c986e222
    evidence:
      source: deep
  scope:
    root: crates/ruff_python_literal
    paths:
      - src/**
---

# ruff_python_literal Colocated Unit Testing Strategy: Before Implementing Modifying Parser Specifications That

Scope: applies to `crates/ruff_python_literal/src/**`.

These rules are ALWAYS ACTIVE for:
- Parsing and formatting modules within ruff_python_literal handling string syntax and literal tokenization.
- Unit test suites validating syntax rules, format specifiers, and parser error variants.

### Rules

- **R-97B886A6-001** MUST: Before implementing or modifying parser specifications that depend on external dependencies, the consumer MUST inspect the repository lock artifact to verify the exact resolved dependency versions.

### Verify

- Discover and run the project test execution command for the target literal parsing module.
- Execute the repository code quality verification script to ensure all parsing unit tests pass without warnings.

**Accept when:**

- All unit tests in the literal parsing module pass successfully.
- All syntax parsing error branches and valid format permutations return expected structured variants without unexpected failure.

<enforcement>
Claude Code MUST NOT skip or defer verification.
- Verified by: Automated continuous integration pipeline running the test suite on every pull request.
- Verified by: Peer code review verifying that new parsing logic is accompanied by colocated unit test assertions.
- Violation handling: Continuous integration failure blocking pull request merge if tests fail or test coverage for parser branches is omitted.
- Violation handling: Review request rejection when parser modifications lack corresponding unit test validation.
- Exception process: Architectural review sign-off documented in issue tracking system for experimental parser prototypes.
</enforcement>
