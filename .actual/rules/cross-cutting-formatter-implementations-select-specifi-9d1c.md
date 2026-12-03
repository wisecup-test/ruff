---
version: 2
name: cross-cutting-formatter-implementations-select-specifi-9d1c
description: "Adoption of SuiteKind for Compound Statement Suite Formatting: Formatter Implementations Select Specific Suitekind Variant"
metadata:
  actual:
    adr_id: 9d1c1912-5cef-4fe8-a221-e4c1628adaf3
    status: accepted
    candidate_group_id: c73e0ff0-c8ed-4966-ad3e-1637c7a1e86b
    evidence:
      source: deep
  scope:
    root: crates/ruff_python_formatter
    paths:
      - src/module/**
      - src/other/**
      - src/statement/**
---

# Adoption of SuiteKind for Compound Statement Suite Formatting: Formatter Implementations Select Specific Suitekind Variant

Scope: applies to `crates/ruff_python_formatter/src/module/**`, `crates/ruff_python_formatter/src/other/**`, `crates/ruff_python_formatter/src/statement/**`.

These rules are ALWAYS ACTIVE for:
- Formatting components that handle compound AST nodes containing statement suites or statement blocks.
- Module and clause formatting implementations that serialize sequences of child statements.

### Rules

- **R-9D1C1912-001** SHOULD: Formatter implementations SHOULD select the specific SuiteKind variant that matches the syntactic enclosing structure to ensure context-appropriate blank-line thresholds and trailing-trivia handling.

### Verify

- Discover the workspace build and test tool from the project manifest and execute the formatter test suite.
- Discover the repository static analysis and linting configuration to verify adherence to module boundary rules.

**Accept when:**

- All discovered formatter test suites pass with zero regressions across compound statement formatting test cases.
- No direct ad-hoc suite formatting logic exists outside of the SuiteKind delegation path.

<enforcement>
Claude Code MUST NOT skip or defer verification.
- Verified by: Automated regression and unit test suites executed during continuous integration workflows.
- Verified by: Peer code review validating that compound statement formatters delegate block formatting through SuiteKind.
- Violation handling: Pull requests introducing direct ad-hoc suite formatting logic are rejected during automated checks or review.
- Violation handling: Violations require refactoring to delegate block serialization to the standard suite abstraction.
- Exception process: Exceptions require documented technical justification demonstrating syntactic incompatibility with existing suite kinds, approved by the architecture maintainers.
</enforcement>
