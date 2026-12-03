---
version: 2
name: cross-cutting-definition-semantic-entity-analysis-lint-0fc9
description: "Adoption of ruff_python_semantic::Definition for Semantic Entity Analysis: Linter Rules Docstring Analysis Modules Requiring"
metadata:
  actual:
    adr_id: 0fc92b22-05f4-499c-a84b-6adb31808b42
    status: accepted
    candidate_group_id: 1401a4d6-3cfc-42ca-978a-228e05121494
    evidence:
      source: deep
  scope:
    root: crates/ruff_linter
    paths:
      - src/docstrings/**
      - src/rules/**
---

# Adoption of ruff_python_semantic::Definition for Semantic Entity Analysis: Linter Rules Docstring Analysis Modules Requiring

Scope: applies to `crates/ruff_linter/src/docstrings/**`, `crates/ruff_linter/src/rules/**`.

These rules are ALWAYS ACTIVE for:
- Linter rule implementations that evaluate Python definitions, symbol visibility, annotations, or docstrings.
- Docstring parsing, sectioning, and summary validation modules within the linting engine.

### Rules

- **R-0FC92B22-001** MUST: Linter rules and docstring analysis modules requiring semantic entity resolution MUST query semantic context through ruff_python_semantic::Definition rather than implementing ad-hoc scope resolution.

### Verify

- Discover and execute the project workspace compilation command to verify interface compatibility across all modules consuming semantic definitions.
- Discover and run the project test suite for rules and docstring modules to verify semantic resolution behavior.

**Accept when:**

- All rule implementations and docstring inspection modules compile without direct scope re-implementations and resolve semantic context through ruff_python_semantic::Definition.
- Static analysis passes without unmanaged AST scope inspection in modules governed by semantic definition policies.

<enforcement>
Claude Code MUST NOT skip or defer verification.
- Verified by: Automated continuous integration checks that validate module dependency boundaries and compile-time interface conformance.
- Verified by: Peer review on all changes modifying semantic queries or introducing new lint rules.
- Violation handling: Pull requests introducing local re-implementations of definition semantics or bypassing ruff_python_semantic::Definition will be blocked by automated review gates.
- Violation handling: Identified violations must be refactored to consume the shared semantic definition interface.
- Exception process: Developers must submit an architecture exception request with benchmark data demonstrating why standard semantic model resolution cannot satisfy performance or isolation constraints.
- Exception process: Exceptions require sign-off from the static analysis architecture maintainers prior to merging.
</enforcement>
