---
version: 2
name: cross-cutting-ast-formatting-implementations-that-eval-91af
description: "Adopt StringLikeExtensions Module for Formatter AST Node Inspection: Ast Formatting Implementations That Evaluate Lay"
metadata:
  actual:
    adr_id: 91af02cb-91ad-4ef5-875b-8c3558c6c07e
    status: accepted
    candidate_group_id: 2e8de913-10f7-451b-ab47-e409c1895f95
    evidence:
      source: deep
  scope:
    root: crates/ruff_python_formatter
    paths:
      - src/expression/**
      - src/other/**
      - src/statement/**
---

# Adopt StringLikeExtensions Module for Formatter AST Node Inspection: Ast Formatting Implementations That Evaluate Lay

Scope: applies to `crates/ruff_python_formatter/src/expression/**`, `crates/ruff_python_formatter/src/other/**`, `crates/ruff_python_formatter/src/statement/**`.

These rules are ALWAYS ACTIVE for:
- Syntax formatting modules responsible for rendering expressions, statements, and argument lists that can contain or operate on string-like constructs.
- AST node formatting implementations requiring layout decisions based on string properties, delimiters, or interpolation boundaries.

### Rules

- **R-91AF02CB-001** MUST: AST formatting implementations that evaluate or lay out syntax nodes possessing string-like behavior MUST query those capabilities through the StringLikeExtensions interface rather than directly inspecting node variants.

### Verify

- Discover the repository build script and run static analysis checks across formatting modules.
- Discover the test runner from project metadata and execute formatter test suites to confirm consistent formatting output.

**Accept when:**

- All formatting test suites execute successfully without formatting regressions or layout discrepancies.
- Static verification and contract checks confirm that string-like AST inspections route through the designated extension trait.

<enforcement>
Claude Code MUST NOT skip or defer verification.
- Verified by: Continuous integration pipelines executing automated static analysis and test suite verification.
- Verified by: Peer code review verifying that new formatting implementations consume shared extension contracts.
- Violation handling: Pull requests introducing duplicate string inspection or bypassing the shared extension trait are blocked during review until refactored.
- Exception process: Exceptions require architectural review and approval by the engine maintainers, documented alongside the rationale for bypassing shared string-like abstractions.
</enforcement>
