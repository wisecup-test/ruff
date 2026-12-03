---
version: 2
name: cross-cutting-syntax-tree-formatting-rules-route-fe97
description: "Adopt parenthesize_if_expands Builder for Conditional Syntax Tree Parenthesization: Syntax Tree Formatting Rules Route Conditional"
metadata:
  actual:
    adr_id: fe9762a6-1b07-4fa3-a8e4-c4166b8bcffb
    status: accepted
    candidate_group_id: 8fa53e71-b50c-494c-855e-c29a15e8fae1
    evidence:
      source: deep
  scope:
    root: crates/ruff_python_formatter
    paths:
      - src/expression/**
      - src/pattern/**
      - src/statement/**
---

# Adopt parenthesize_if_expands Builder for Conditional Syntax Tree Parenthesization: Syntax Tree Formatting Rules Route Conditional

Scope: applies to `crates/ruff_python_formatter/src/expression/**`, `crates/ruff_python_formatter/src/pattern/**`, `crates/ruff_python_formatter/src/statement/**`.

These rules are ALWAYS ACTIVE for:
- Formatting rules for expressions, statements, and patterns that require optional or expansion-triggered enclosing parentheses.

### Rules

- **R-FE9762A6-001** MUST: Syntax tree formatting rules MUST route conditional parenthesization through crate::builders::parenthesize_if_expands whenever an expression, statement, or pattern requires enclosing parentheses upon layout expansion.

### Verify

- Discover the workspace build and test execution commands from the repository manifest and execute all formatting engine unit tests.
- Locate and run the integration test suite comparing formatted syntax trees against expected snapshot fixtures.
- Execute the repository linter and static verification checks to confirm compliance with formatting module conventions.

**Accept when:**

- All syntax node formatting tests pass with identical output across single-line and expanded multiline fixtures.
- No formatting rule introduces redundant or missing parentheses during layout expansion.
- Static analysis and verification suites execute with zero failures or regressions.

<enforcement>
Claude Code MUST NOT skip or defer verification.
- Verified by: Continuous integration test suites verifying formatting output against snapshot suites.
- Verified by: Automated static analysis checks enforcing architectural builder usage patterns.
- Verified by: Peer review for changes introducing new syntax node formatting rules.
- Violation handling: Pull requests containing custom manual parenthesization logic instead of builder primitives are blocked until refactored.
- Violation handling: Snapshot test discrepancies caused by improper parenthesization trigger immediate build failure.
- Exception process: Exceptions require documented architectural review demonstrating why the standard builder cannot accommodate specific grammar delimiter requirements.
</enforcement>
