---
version: 2
name: cross-cutting-helpers-python-ast-node-interrogation-fe77
description: "Adoption of ruff_python_ast::helpers for Python AST Node Interrogation: Ast Analysis Passes Lint Rule Implementations"
metadata:
  actual:
    adr_id: fe77fcc2-c771-477e-b03f-9aaef92498e3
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

# Adoption of ruff_python_ast::helpers for Python AST Node Interrogation: Ast Analysis Passes Lint Rule Implementations

Scope: applies to `crates/ruff_linter/src/checkers/ast/analyze/**`, `crates/ruff_linter/src/rules/**`.

These rules are ALWAYS ACTIVE for:
- AST-based lint rule implementations and statement checker passes that inspect or traverse Python syntax tree structures.
- Shared helper modules providing AST querying and syntax tree manipulation utilities.

### Rules

- **R-FE77FCC2-001** MUST: AST analysis passes and lint rule implementations MUST use ruff_python_ast::helpers utility functions for common Python AST node interrogation, comparison, and traversal rather than implementing ad-hoc AST pattern matching.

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
