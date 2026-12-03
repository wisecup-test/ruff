---
version: 2
name: cross-cutting-formatters-propagate-node-reference-meta-55be
description: "maybe_parenthesize_expression Child Expression Formatting Architecture: Formatters Propagate Node Reference Metadata Layout"
metadata:
  actual:
    adr_id: 55bedfe4-a439-4e25-8471-b082c12ad679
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

# maybe_parenthesize_expression Child Expression Formatting Architecture: Formatters Propagate Node Reference Metadata Layout

Scope: applies to `crates/ruff_python_formatter/src/expression/**`, `crates/ruff_python_formatter/src/other/**`, `crates/ruff_python_formatter/src/statement/**`.

These rules are ALWAYS ACTIVE for:
- All AST node formatting implementations that enclose nested child expressions, including statements, expressions, and compound clauses
- Formatting handlers configuring expression line-breaking and precedence layout policies

### Rules

- **R-55BEDFE4-001** SHOULD: Formatters SHOULD propagate node reference metadata and layout context when invoking maybe_parenthesize_expression to ensure accurate comment attachment and range tracking.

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
