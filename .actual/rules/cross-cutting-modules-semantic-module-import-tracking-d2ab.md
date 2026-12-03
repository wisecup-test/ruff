---
version: 2
name: cross-cutting-modules-semantic-module-import-tracking-d2ab
description: "Adoption of ruff_python_semantic::Modules for Semantic Module and Import Tracking: Rule Implementations Combine Ruff Python Semantic"
metadata:
  actual:
    adr_id: d2ab5e67-a2f3-4150-a2da-041459c9948d
    status: accepted
    candidate_group_id: 08aeb78b-4798-4d81-9b0b-adc298a9fc9b
    evidence:
      source: deep
  scope:
    root: crates/ruff_linter
    paths:
      - src/rules/**
---

# Adoption of ruff_python_semantic::Modules for Semantic Module and Import Tracking: Rule Implementations Combine Ruff Python Semantic

Scope: applies to `crates/ruff_linter/src/rules/**`.

These rules are ALWAYS ACTIVE for:
- Analysis passes that detect or validate usages of external libraries or standard modules
- Semantic evaluation functions operating over syntax trees requiring import awareness

### Rules

- **R-D2AB5E67-001** MAY: Rule implementations MAY combine ruff_python_semantic::Modules queries with lexical scope constraints from ruff_python_semantic::ScopeKind when module usage is restricted to specific scopes.

### Verify

- Discover and run the workspace test suite from the repository build configuration to verify semantic rule evaluations.
- Execute the project static analysis and lint verification task defined in the workspace manifest.

**Accept when:**

- All rule implementations targeting external modules query ruff_python_semantic::Modules before performing abstract syntax tree traversal.
- The workspace test suite completes with zero failures across all rule test fixtures.
- Static analysis checks pass with zero reported violations on semantic rule code.

<enforcement>
Claude Code MUST NOT skip or defer verification.
- Verified by: Automated continuous integration test suites validating rule execution against test fixtures.
- Verified by: Peer code review verifying semantic query patterns prior to merging rule additions.
- Violation handling: Pull requests lacking required module presence queries are blocked from merging.
- Violation handling: Non-compliant rule implementations must be refactored to use the semantic module query interface.
- Exception process: Submit an architectural review request detailing why module-level gating is inapplicable for the specific rule.
- Exception process: Obtain explicit approval from the core analysis maintainers before merging non-gated rules.
</enforcement>
