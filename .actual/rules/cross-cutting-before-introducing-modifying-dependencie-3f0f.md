---
version: 2
name: cross-cutting-before-introducing-modifying-dependencie-3f0f
description: "ruff_python_ast AST Query Module for IDE Node Resolution: Before Introducing Modifying Dependencies Ruff Python"
metadata:
  actual:
    adr_id: 3f0f855b-7a21-484f-b227-37a93b7ae8ff
    status: accepted
    candidate_group_id: 659f1627-18ee-4dec-94cc-072bdcdb5952
    evidence:
      source: deep
  scope:
    root: crates/ty_ide
    paths:
      - src/**
---

# ruff_python_ast AST Query Module for IDE Node Resolution: Before Introducing Modifying Dependencies Ruff Python

Scope: applies to `crates/ty_ide/src/**`.

These rules are ALWAYS ACTIVE for:
- Implementation of IDE language services including selection range expansion and code action targeting.
- Modules requiring mapping from source text offsets or ranges to syntax tree elements.

### Rules

- **R-3F0F855B-001** MUST: Before introducing or modifying dependencies on ruff_python_ast, developers MUST discover the repository dependency manifest and lock artifact to inspect and verify the exact resolved version.

### Verify

- Discover the workspace test runner from repository build manifests and execute the test suite covering IDE features and syntax range queries.
- Execute the repository code quality verification script to ensure AST query call sites comply with codebase conventions.

**Accept when:**

- Syntax query tests for selection range and code action features pass against the parsed AST representation without regressions.
- All IDE feature modules resolve source positions to syntax tree nodes using the centralized AST query function.

<enforcement>
Claude Code MUST NOT skip or defer verification.
- Verified by: Automated snapshot test suites validating syntax node resolution across diverse source code constructs.
- Verified by: Peer code review verifying that IDE features rely on covering_node rather than custom AST traversal passes.
- Violation handling: Pull requests introducing independent AST search loops for position resolution will be blocked during code review.
- Violation handling: Violations discovered in existing modules will be refactored to use the centralized covering_node utility.
- Exception process: Exceptions for non-hierarchical or specialized syntax searches require approval from the language tooling maintainers and documented rationale.
</enforcement>
