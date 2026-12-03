---
version: 2
name: cross-cutting-formatter-implementations-combine-tuplep-d858
description: "Standardized Tuple Parenthesization via TupleParentheses: Formatter Implementations Combine Tupleparentheses Maybe Parenthesize"
metadata:
  actual:
    adr_id: d858c722-1cf0-4e64-9827-a7ef36820339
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

# Standardized Tuple Parenthesization via TupleParentheses: Formatter Implementations Combine Tupleparentheses Maybe Parenthesize

Scope: applies to `crates/ruff_python_formatter/src/expression/**`, `crates/ruff_python_formatter/src/other/**`, `crates/ruff_python_formatter/src/statement/**`.

These rules are ALWAYS ACTIVE for:
- Formatting rules for statements, expressions, and clauses that enclose child expressions where tuple parenthesis rules apply.
- Implementations of node formatting contracts within the syntax formatter module.

### Rules

- **R-D858C722-001** SHOULD: Formatter implementations SHOULD combine TupleParentheses with maybe_parenthesize_expression and Parenthesize when handling expressions whose parenthesization depends on line layout constraints.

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
