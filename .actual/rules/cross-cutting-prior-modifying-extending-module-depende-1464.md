---
version: 2
name: cross-cutting-prior-modifying-extending-module-depende-1464
description: "maybe_parenthesize_expression Child Expression Formatting Architecture: Prior Modifying Extending Module Dependencies Developers"
metadata:
  actual:
    adr_id: 146444f1-e744-43c7-90c2-12e62b5f0380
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

# maybe_parenthesize_expression Child Expression Formatting Architecture: Prior Modifying Extending Module Dependencies Developers

Scope: applies to `crates/ruff_python_formatter/src/expression/**`, `crates/ruff_python_formatter/src/other/**`, `crates/ruff_python_formatter/src/statement/**`.

These rules are ALWAYS ACTIVE for:
- All AST node formatting implementations that enclose nested child expressions, including statements, expressions, and compound clauses
- Formatting handlers configuring expression line-breaking and precedence layout policies

### Rules

- **R-146444F1-001** MUST: Prior to modifying or extending module dependencies, developers MUST discover the dependency manifest and authoritative resolution artifact to resolve exact component specifications without relying on ungrounded version assumptions.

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
