---
version: 2
name: cross-cutting-helpers-python-ast-node-interrogation-15c2
description: "Adoption of ruff_python_ast::helpers for Python AST Node Interrogation: Ast Inspection Logic That Reused Across"
metadata:
  actual:
    adr_id: 15c21f75-bd91-4406-96c4-996fb4869ab1
    status: accepted
    candidate_group_id: e52e144e-a955-4157-ab90-9d6ae92f0f11
    evidence:
      source: deep
  scope:
    root: crates/ruff_linter
    paths:
      - src/checkers/ast/analyze/**
      - src/rules/**
---

# Adoption of ruff_python_ast::helpers for Python AST Node Interrogation: Ast Inspection Logic That Reused Across

Scope: applies to `crates/ruff_linter/src/checkers/ast/analyze/**`, `crates/ruff_linter/src/rules/**`.

These rules are ALWAYS ACTIVE for:
- AST-based lint rule implementations and statement checker passes that inspect or traverse Python syntax tree structures.
- Shared helper modules providing AST querying and syntax tree manipulation utilities.

### Rules

- **R-15C21F75-001** SHOULD: AST inspection logic that is reused across multiple lint rules or statement checkers SHOULD be centralized within the shared helper module rather than duplicated across rule implementations.

### Verify

- Discover the workspace test execution script in the repository configuration and run unit tests for the AST helper and rule analyzer modules.
- Inspect the continuous integration configuration for static analysis and lint checks, and run the designated check command to verify compliance.

**Accept when:**

- All unit tests exercising AST node interrogation and lint rule evaluation pass successfully without regression.
- Static analysis checks confirm that syntax tree inspection conforms to established AST helper patterns without duplicate traversal implementations.

<enforcement>
Claude Code MUST NOT skip or defer verification.
- Verified by: Automated continuous integration test suite executions exercising AST helpers and rule analyzers across syntax variations.
- Verified by: Peer review during code changes ensuring new AST queries utilize shared helper utilities instead of introducing local ad-hoc traversals.
- Violation handling: Pull requests introducing duplicate AST inspection logic where shared helpers exist will be blocked pending refactoring into helper routines.
- Violation handling: Discovered ad-hoc AST pattern matching will be scheduled for consolidation into the shared helper module.
- Exception process: Submit an architectural review request to the engine maintainers detailing the unique AST inspection requirement and justifying why shared helper integration is unfeasible.
</enforcement>
