---
version: 2
name: cross-cutting-formatters-handling-compound-structures-bada
description: "Adopt parenthesize_if_expands Builder for Conditional Syntax Tree Parenthesization: Formatters Handling Compound Structures Such Tuples"
metadata:
  actual:
    adr_id: bada2301-6573-475d-956d-ef6734755ba8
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

# Adopt parenthesize_if_expands Builder for Conditional Syntax Tree Parenthesization: Formatters Handling Compound Structures Such Tuples

Scope: applies to `crates/ruff_python_formatter/src/expression/**`, `crates/ruff_python_formatter/src/pattern/**`, `crates/ruff_python_formatter/src/statement/**`.

These rules are ALWAYS ACTIVE for:
- Formatting rules for expressions, statements, and patterns that require optional or expansion-triggered enclosing parentheses.

### Rules

- **R-BADA2301-001** SHOULD: Formatters handling compound structures such as tuples, assignments, or parameter clauses SHOULD combine parenthesize_if_expands with structural comma and comment formatting helpers.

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
