---
version: 2
name: cross-cutting-anynoderef-ast-node-representation-analy-e9e9
description: "Adoption of ruff_python_ast::AnyNodeRef for AST Node Representation: Analysis Rules Extract Source Positions Token"
metadata:
  actual:
    adr_id: e9e996f9-672e-4a56-9a6f-4aa5e08777a6
    status: accepted
    candidate_group_id: ec30f9ba-ec66-4e7a-9ada-b08bcb416e6e
    evidence:
      source: deep
  scope:
    root: crates/ruff_linter
    paths:
      - src/fix/**
      - src/rules/flake8_simplify/rules/**
---

# Adoption of ruff_python_ast::AnyNodeRef for AST Node Representation: Analysis Rules Extract Source Positions Token

Scope: applies to `crates/ruff_linter/src/fix/**`, `crates/ruff_linter/src/rules/flake8_simplify/rules/**`.

These rules are ALWAYS ACTIVE for:
- Syntax tree traversal and node inspection within linting rules and semantic validation routines
- Diagnostic edit builders and code fix generation utilities querying node ranges

### Rules

- **R-E9E996F9-001** SHOULD: Analysis rules SHOULD extract source positions and token ranges directly through ruff_python_ast::AnyNodeRef capabilities rather than re-traversing parent structures.

### Verify

- Discover and execute the repository test suite to verify that rule implementations using AST node references pass all unit and regression test suites.
- Discover and execute the static analysis and type checking verification scripts configured in the project manifest to ensure clean compilation without lifetime or type errors.

**Accept when:**

- All unit tests and integration tests for rule checks and fix generators pass with zero failures.
- Static verification scripts complete successfully with zero type or lifetime errors.

<enforcement>
Claude Code MUST NOT skip or defer verification.
- Verified by: Continuous integration pipelines executing repository test suites and static analysis checks on every pull request.
- Verified by: Peer code review confirming that rule implementations conform to borrowed node reference guidelines.
- Violation handling: Pull requests introducing owned node clones or bypassing the reference abstraction are rejected during review.
- Violation handling: Automated build checks fail on lifetime or type mismatches.
- Exception process: Submit an architectural exception request detailing why borrowed node references cannot fulfill the operational requirements, subject to tech lead sign-off.
</enforcement>
