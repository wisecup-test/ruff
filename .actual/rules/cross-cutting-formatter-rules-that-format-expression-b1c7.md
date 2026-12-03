---
version: 2
name: cross-cutting-formatter-rules-that-format-expression-b1c7
description: "Standardized Tuple Parenthesization via TupleParentheses: Formatter Rules That Format Expression Nodes"
metadata:
  actual:
    adr_id: b1c72818-9413-4c36-9b49-1033917832ec
    status: accepted
    candidate_group_id: ea2cb42e-9630-4a3c-a1e2-4d6e6898a147
    evidence:
      source: deep
  scope:
    root: crates/ruff_python_formatter
    paths:
      - src/expression/**
      - src/other/**
      - src/statement/**
---

# Standardized Tuple Parenthesization via TupleParentheses: Formatter Rules That Format Expression Nodes

Scope: applies to `crates/ruff_python_formatter/src/expression/**`, `crates/ruff_python_formatter/src/other/**`, `crates/ruff_python_formatter/src/statement/**`.

These rules are ALWAYS ACTIVE for:
- Formatting rules for statements, expressions, and clauses that enclose child expressions where tuple parenthesis rules apply.
- Implementations of node formatting contracts within the syntax formatter module.

### Rules

- **R-B1C72818-001** MUST: Formatter rules that format expression nodes capable of evaluating to tuples MUST delegate parenthesization configuration to TupleParentheses.

### Verify

- Discover the project test execution command from repository metadata and run the formatter test suite.
- Discover and run the project static analysis and linting command to verify adherence to module import boundaries.

**Accept when:**

- All formatter test fixtures and syntax verification suites pass without regression.
- No direct or ad-hoc tuple parenthesis emission logic is introduced outside the designated module abstraction.

<enforcement>
Claude Code MUST NOT skip or defer verification.
- Verified by: Continuous integration test suite executions verifying formatter output against syntax test cases.
- Verified by: Automated code review checks validating adherence to internal module contracts and architectural boundaries.
- Violation handling: Pull requests introducing ad-hoc tuple parenthesization logic without TupleParentheses will be rejected during review.
- Violation handling: Test failures in formatting snapshot verification will block continuous integration pipelines.
- Exception process: Exceptions must be documented in code review with an explicit rationale detailing why standard tuple parenthesization rules cannot accommodate the specific grammatical position.
</enforcement>
