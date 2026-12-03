---
version: 2
name: cross-cutting-formatters-not-duplicate-precedence-comp-1369
description: "maybe_parenthesize_expression Child Expression Formatting Architecture: Formatters Not Duplicate Precedence Comparison Logic"
metadata:
  actual:
    adr_id: 1369e14a-3542-43bd-a46f-68486b475d60
    status: accepted
    candidate_group_id: 45e6f71d-40fd-4355-949c-8f4db473e9a4
    evidence:
      source: deep
  scope:
    root: crates/ruff_python_formatter
    paths:
      - src/expression/**
      - src/other/**
      - src/statement/**
---

# maybe_parenthesize_expression Child Expression Formatting Architecture: Formatters Not Duplicate Precedence Comparison Logic

Scope: applies to `crates/ruff_python_formatter/src/expression/**`, `crates/ruff_python_formatter/src/other/**`, `crates/ruff_python_formatter/src/statement/**`.

These rules are ALWAYS ACTIVE for:
- All AST node formatting implementations that enclose nested child expressions, including statements, expressions, and compound clauses
- Formatting handlers configuring expression line-breaking and precedence layout policies

### Rules

- **R-1369E14A-001** MUST_NOT: Formatters MUST NOT duplicate precedence comparison logic or line-break parenthesization heuristics outside the centralized expression formatting module.

### Verify

- Discover and run the project test execution tool to validate formatting test suites across language fixture corpora.
- Execute repository static verification checks to confirm formatting rules adhere to centralized expression module delegation.

**Accept when:**

- All AST statement and expression formatting test suites execute with zero failures across the syntax fixture corpora.
- Verification checks confirm that all child expression formatting within statement and clause handlers routes through the centralized parenthesization API without manual token emission.

<enforcement>
Claude Code MUST NOT skip or defer verification.
- Verified by: Continuous integration test suites running syntax formatting fixture corpora
- Verified by: Peer code review verifying that AST node formatters invoke centralized expression formatting APIs rather than generating manual parentheses
- Violation handling: Pull requests that implement custom parenthesis emission or bypass centralized child expression formatting will be rejected during review and required to adopt maybe_parenthesize_expression.
- Exception process: Any exception to centralized child expression formatting must be accompanied by technical documentation detailing why standard precedence and layout routines cannot accommodate the syntax construct.
</enforcement>
