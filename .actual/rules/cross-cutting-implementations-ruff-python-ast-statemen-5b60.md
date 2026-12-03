---
version: 2
name: cross-cutting-implementations-ruff-python-ast-statemen-5b60
description: "Adoption of ruff_python_ast StatementVisitor for AST Statement Inspection: Implementations Ruff Python Ast Statement Visitor"
metadata:
  actual:
    adr_id: 5b6041bc-4fa5-40f9-8947-fadbd721e1f7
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

# Adoption of ruff_python_ast StatementVisitor for AST Statement Inspection: Implementations Ruff Python Ast Statement Visitor

Scope: applies to `crates/ruff_linter/src/checkers/**`, `crates/ruff_linter/src/rules/**`.

These rules are ALWAYS ACTIVE for:
- Rule modules and semantic checkers performing syntax analysis across statement nodes.
- Transformations and AST-level inspections within the linter analysis pipeline.

### Rules

- **R-5B6041BC-001** MUST_NOT: Implementations of ruff_python_ast::statement_visitor::StatementVisitor MUST NOT perform diagnostic reporting or semantic mutation outside the designated visitor methods.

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
