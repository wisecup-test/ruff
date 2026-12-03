---
version: 2
name: cross-cutting-syntax-node-queries-operating-parsed-9950
description: "ruff_python_ast AST Query Module for IDE Node Resolution: Syntax Node Queries Operating Parsed Module"
metadata:
  actual:
    adr_id: 99508123-b1d1-4f91-a134-47eae06dd0f4
    status: accepted
    candidate_group_id: 659f1627-18ee-4dec-94cc-072bdcdb5952
    evidence:
      source: deep
  scope:
    root: crates/ty_ide
    paths:
      - src/**
---

# ruff_python_ast AST Query Module for IDE Node Resolution: Syntax Node Queries Operating Parsed Module

Scope: applies to `crates/ty_ide/src/**`.

These rules are ALWAYS ACTIVE for:
- Implementation of IDE language services including selection range expansion and code action targeting.
- Modules requiring mapping from source text offsets or ranges to syntax tree elements.

### Rules

- **R-99508123-001** MUST: Syntax node queries operating on parsed module representations MUST accept source text offsets or ranges and retrieve the covering AnyNodeRef through covering_node.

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
