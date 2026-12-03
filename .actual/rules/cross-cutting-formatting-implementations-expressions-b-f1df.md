---
version: 2
name: cross-cutting-formatting-implementations-expressions-b-f1df
description: "BinaryLike Module Adoption for Binary-Form Expression Formatting: Formatting Implementations Expressions Binary Operand Layouts"
metadata:
  actual:
    adr_id: f1dfbf37-1499-490a-a024-d13c0ba0eec7
    status: accepted
    candidate_group_id: e05633a5-ba9e-4a56-af86-9aea868b23b8
    evidence:
      source: deep
  scope:
    root: crates/ruff_python_formatter
    paths:
      - src/expression/**
---

# BinaryLike Module Adoption for Binary-Form Expression Formatting: Formatting Implementations Expressions Binary Operand Layouts

Scope: applies to `crates/ruff_python_formatter/src/expression/**`.

These rules are ALWAYS ACTIVE for:
- Expression formatting modules handling binary operations, boolean expressions, and comparison operations.
- Abstract syntax tree nodes with dual-operand or chained-operand visual representations.

### Rules

- **R-F1DFBF37-001** MUST: Formatting implementations for expressions with binary operand layouts MUST delegate layout calculation and operand handling to the BinaryLike module abstraction.

### Verify

- Discover the repository build and test runner script from the project root and execute the test suite for expression formatting modules.
- Execute the repository linter and format validation check to verify conformity with structural conventions.
- Run repository snapshot test suites to ensure layout stability across all formatted expression variants.

**Accept when:**

- All expression formatting tests covering binary, boolean, and comparison operations pass without error.
- Snapshot test outputs match expected formatted code without regression in line wrapping or operator alignment.
- No duplicate line-wrapping algorithms exist in expression formatters implementing binary-like syntax.

<enforcement>
Claude Code MUST NOT skip or defer verification.
- Verified by: Continuous integration test suites and snapshot verification workflows.
- Verified by: Architectural peer review of all pull requests altering expression formatting modules.
- Violation handling: Pull requests introducing bespoke binary expression layout logic without using BinaryLike will be blocked.
- Violation handling: Code review comments will require refactoring to conform to the shared BinaryLike abstraction.
- Exception process: Exceptions require architectural review demonstrating that an expression layout cannot be expressed via BinaryLike.
- Exception process: Approved exceptions must be documented in the relevant formatting module with explicit rationale.
</enforcement>
