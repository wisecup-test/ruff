---
version: 2
name: cross-cutting-name-name-syntax-parser-modules-a34b
description: "Standardize Identifier Representation on ruff_python_ast::name::Name: Syntax Parser Modules Use Ruff Python"
metadata:
  actual:
    adr_id: a34b84bc-9c30-46f5-a66b-582699f3f374
    status: accepted
    candidate_group_id: 14198e6d-242b-423e-863d-7a9c52e9b6e9
    evidence:
      source: deep
  scope:
    root: crates/ruff_python_parser
    paths:
      - src/parser/**
---

# Standardize Identifier Representation on ruff_python_ast::name::Name: Syntax Parser Modules Use Ruff Python

Scope: applies to `crates/ruff_python_parser/src/parser/**`.

These rules are ALWAYS ACTIVE for:
- Syntax parsing and abstract syntax tree construction logic for language identifiers, bindings, and expressions.
- Error recovery mechanisms that generate or repair syntax tree identifier nodes.

### Rules

- **R-A34B84BC-001** MUST: Syntax parser modules MUST use ruff_python_ast::name::Name as the canonical data type for all parsed identifiers, variable references, and syntax binding names in constructed abstract syntax tree nodes.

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
