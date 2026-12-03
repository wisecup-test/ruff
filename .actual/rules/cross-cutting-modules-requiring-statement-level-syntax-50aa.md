---
version: 2
name: cross-cutting-modules-requiring-statement-level-syntax-50aa
description: "Adoption of ruff_python_ast StatementVisitor for AST Statement Inspection: Modules Requiring Statement Level Syntax Traversal"
metadata:
  actual:
    adr_id: 50aa3dd5-a66e-4d3c-8576-e28cc6c963be
    status: accepted
    candidate_group_id: 64ab30f4-5c9f-4604-94be-e6977510b590
    evidence:
      source: deep
  scope:
    root: crates/ruff_linter
    paths:
      - src/checkers/**
      - src/rules/**
---

# Adoption of ruff_python_ast StatementVisitor for AST Statement Inspection: Modules Requiring Statement Level Syntax Traversal

Scope: applies to `crates/ruff_linter/src/checkers/**`, `crates/ruff_linter/src/rules/**`.

These rules are ALWAYS ACTIVE for:
- Rule modules and semantic checkers performing syntax analysis across statement nodes.
- Transformations and AST-level inspections within the linter analysis pipeline.

### Rules

- **R-50AA3DD5-001** MUST: Modules requiring statement-level syntax traversal MUST implement or invoke the ruff_python_ast::statement_visitor::StatementVisitor interface rather than constructing ad-hoc statement recursion loops.

### Verify

- Discover the workspace test runner command from the repository build configuration and execute the suite of tests targeting AST visitor rules.
- Discover the repository static analysis and formatting command from project metadata and verify zero compiler or linting warnings across visitor implementations.

**Accept when:**

- All unit and integration tests for statement visitor implementations pass without errors.
- Static verification and linter checks pass with zero warnings across modules adopting the visitor trait.
- No direct ad-hoc recursion loops over statement collections exist in rule implementations where the visitor trait applies.

<enforcement>
Claude Code MUST NOT skip or defer verification.
- Verified by: Continuous integration test passes validating rule and checker behaviors.
- Verified by: Peer code review checking adherence to standard visitor patterns for AST traversal.
- Violation handling: Code reviews will reject pull requests introducing ad-hoc statement recursion loops where the visitor trait is applicable.
- Violation handling: Flag and refactor custom statement iteration routines during routine module maintenance.
- Exception process: Exceptions require documented justification demonstrating why the standard visitor trait cannot fulfill specialized traversal needs, approved by maintainers.
</enforcement>
