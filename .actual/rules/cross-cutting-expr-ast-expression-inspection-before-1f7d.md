---
version: 2
name: cross-cutting-expr-ast-expression-inspection-before-1f7d
description: "Adoption of ruff_python_ast::Expr for AST Expression Inspection: Before Implementing Modifying Code That References"
metadata:
  actual:
    adr_id: 1f7d093b-8707-4318-99e3-d816d5d5c5fc
    status: accepted
    candidate_group_id: c2332a8a-d9fc-48da-afea-3dd8501dcc47
    evidence:
      source: deep
  scope:
    root: crates/ruff_linter
    paths:
      - src/checkers/ast/analyze/**
      - src/rules/**
---

# Adoption of ruff_python_ast::Expr for AST Expression Inspection: Before Implementing Modifying Code That References

Scope: applies to `crates/ruff_linter/src/checkers/ast/analyze/**`, `crates/ruff_linter/src/rules/**`.

These rules are ALWAYS ACTIVE for:
- All lint rule implementations performing syntactic or semantic inspection on expression nodes.
- AST checker passes that traverse and evaluate expression trees.

### Rules

- **R-1F7D093B-001** MUST: Before implementing or modifying code that references external or workspace dependencies, the consumer MUST inspect the project lock file to verify the exact resolved dependency versions.

### Verify

- Discover and run the project static analysis and test validation suites to confirm all expression-inspecting rules compile and pass diagnostic tests.
- Discover and execute the linter verification suite across all rule packages to ensure expression diagnostic fidelity.

**Accept when:**

- All rule diagnostic functions consume ruff_python_ast::Expr nodes and emit crate::Violation instances through crate::checkers::ast::Checker context.
- Expression range retrieval uniformly relies on the ruff_text_size::Ranged abstraction.
- Verification suites pass without missing diagnostic assertions or type regressions across expression inspection passes.

<enforcement>
Claude Code MUST NOT skip or defer verification.
- Verified by: Automated static analysis and compilation checks in continuous integration pipelines.
- Verified by: Peer code review of newly authored or modified lint rule implementations.
- Violation handling: Pull requests introducing uncoordinated AST node parsing or bypassing Checker context will be blocked by continuous integration.
- Violation handling: Violations detected during code review must be refactored to consume standard ruff_python_ast::Expr nodes.
- Exception process: Exceptions must be submitted via architectural review with documented justification demonstrating why expression AST nodes cannot represent the target syntax.
- Exception process: Temporary exemptions require sign-off by the core linter architecture maintainers.
</enforcement>
