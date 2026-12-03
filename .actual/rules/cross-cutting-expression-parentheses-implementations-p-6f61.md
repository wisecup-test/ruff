---
version: 2
name: cross-cutting-expression-parentheses-implementations-p-6f61
description: "Standardized Expression Parenthesization via crate::expression::parentheses: Implementations Pass Explicit Parenthesize Policy Variant"
metadata:
  actual:
    adr_id: 6f61fe01-163a-4ce8-be0d-b9df0145e220
    status: accepted
    candidate_group_id: 079767be-67ac-4a66-8a93-f74c87ac261a
    evidence:
      source: deep
  scope:
    root: crates/ruff_python_formatter
    paths:
      - src/other/**
      - src/statement/**
---

# Standardized Expression Parenthesization via crate::expression::parentheses: Implementations Pass Explicit Parenthesize Policy Variant

Scope: applies to `crates/ruff_python_formatter/src/other/**`, `crates/ruff_python_formatter/src/statement/**`.

These rules are ALWAYS ACTIVE for:
- Formatting rules for statement nodes that contain child expressions.
- Clause and handler formatting rules that wrap conditional expressions, match subjects, or exception expressions.
- Internal formatting modules delegating sub-expression layout to the expression formatting pipeline.

### Rules

- **R-6F61FE01-001** MUST: Implementations MUST pass an explicit Parenthesize policy variant to maybe_parenthesize_expression to declare the parenthesization criteria for each formatted sub-expression.

### Verify

- Discover the repository test runner script from the workspace configuration and execute the test suite targeting statement formatting.
- Execute the repository formatting and lint verification tasks defined in the workspace scripts to confirm stylistic and architectural compliance.

**Accept when:**

- All statement formatting tests execute and pass without syntax regressions or redundant parentheses.
- Code review confirms all sub-expression parenthesization in statement formatters uses maybe_parenthesize_expression with an appropriate Parenthesize policy variant.

<enforcement>
Claude Code MUST NOT skip or defer verification.
- Verified by: Automated continuous integration test suites executing syntax round-trip and formatting snapshot validations.
- Verified by: Peer code reviews required for any modifications to AST statement and clause formatting implementations.
- Violation handling: Pull requests containing direct parenthesis emission or bypassing crate::expression::parentheses are blocked until aligned with standard parenthesization utilities.
- Exception process: Exceptions must be submitted via architectural review with documented syntax constraints proving that the shared parenthesization module cannot accommodate the syntax construct.
</enforcement>
