---
version: 2
name: cross-cutting-parser-architecture-source-token-classif-4f27
description: "ruff_python_ast Module Adoption for Abstract Syntax Tree and Token Representations: Parser Architecture Source Token Classifications Syntax"
metadata:
  actual:
    adr_id: 4f278995-19e6-4f36-ace3-eb17b7ac9715
    status: accepted
    candidate_group_id: fd0b6d84-980d-4de4-89e0-0bbfca91d8fb
    evidence:
      source: deep
  scope:
    root: crates/ruff_python_parser
    paths:
      - src/**
---

# ruff_python_ast Module Adoption for Abstract Syntax Tree and Token Representations: Parser Architecture Source Token Classifications Syntax

Scope: applies to `crates/ruff_python_parser/src/**`.

These rules are ALWAYS ACTIVE for:
- All parsing modules, lexer components, syntax tree construction routines, and syntax error reporters within the syntax engine.

### Rules

- **R-4F278995-001** MUST: The parser architecture MUST source all token classifications, syntax suites, identifiers, and language version specifications directly from the ruff_python_ast module rather than defining duplicate internal AST structures.

### Verify

- Discover the workspace verification script from repository manifests and execute unit and integration test suites.
- Discover and run static type checking and compilation verification routines across the parser and AST modules.
- Execute repository snapshot and regression test suites to verify syntax output consistency.

**Accept when:**

- All parser modules compile successfully against shared ruff_python_ast module types without local type aliasing or duplication.
- Automated snapshot and unit test suites across all parsing components pass with zero failures.
- The module dependency graph verifies strict unidirectional coupling from parser subsystems to the shared AST module.

<enforcement>
Claude Code MUST NOT skip or defer verification.
- Verified by: Continuous integration builds running test and lint checks across the workspace.
- Verified by: Pull request code reviews validating adherence to shared module types.
- Verified by: Automated dependency graph checks verifying unidirectional module imports.
- Violation handling: Pull requests introducing duplicate token definitions or local AST variants will fail automated review and be blocked from merging.
- Violation handling: Deviations require code remediation to align with ruff_python_ast types prior to review approval.
- Exception process: Exceptions for temporary experimental grammar features require architecture team approval documented in a tracking issue.
- Exception process: All granted exceptions must include a scheduled convergence plan to fold new constructs into ruff_python_ast.
</enforcement>
