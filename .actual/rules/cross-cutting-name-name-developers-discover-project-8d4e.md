---
version: 2
name: cross-cutting-name-name-developers-discover-project-8d4e
description: "Standardize Identifier Representation on ruff_python_ast::name::Name: Developers Discover Project Dependency Manifest Resolve"
metadata:
  actual:
    adr_id: 8d4e66f7-7eca-4c21-a88c-f6ee9f6c30f2
    status: accepted
    candidate_group_id: 14198e6d-242b-423e-863d-7a9c52e9b6e9
    evidence:
      source: deep
  scope:
    root: crates/ruff_python_parser
    paths:
      - src/parser/**
---

# Standardize Identifier Representation on ruff_python_ast::name::Name: Developers Discover Project Dependency Manifest Resolve

Scope: applies to `crates/ruff_python_parser/src/parser/**`.

These rules are ALWAYS ACTIVE for:
- Syntax parsing and abstract syntax tree construction logic for language identifiers, bindings, and expressions.
- Error recovery mechanisms that generate or repair syntax tree identifier nodes.

### Rules

- **R-8D4E66F7-001** MUST: Developers MUST discover the project dependency manifest and resolve the exact locked version of internal and external dependencies through the repository lock artifact before implementing AST identifier structures.

### Verify

- Discover and execute the repository unit testing suite targeting parser modules to confirm AST name construction.
- Discover and run the project code quality and type verification checks to validate adherence to shared AST name interfaces.

**Accept when:**

- All unit and integration tests across syntax parsing modules pass successfully without type mismatch or compilation warnings.
- Every AST node containing an identifier resolves to ruff_python_ast::name::Name across all supported syntax constructs.

<enforcement>
Claude Code MUST NOT skip or defer verification.
- Verified by: Automated continuous integration pipeline running full test and lint suites across all parser components.
- Verified by: Architectural review during pull request evaluation preventing raw string identifiers in AST structures.
- Violation handling: Pull requests introducing raw string identifiers or non-standard identifier types in parser AST definitions will be blocked.
- Exception process: Architectural exceptions require formal review and approval by compiler maintainers, documented in an architectural change ticket.
</enforcement>
