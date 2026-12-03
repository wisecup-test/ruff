---
version: 2
name: cross-cutting-anynoderef-heterogeneous-ast-node-refere-a2b0
description: "Adoption of ruff_python_ast::AnyNodeRef for Heterogeneous AST Node Referencing: Formatters Comment Handlers Not Allocate Syntax"
metadata:
  actual:
    adr_id: a2b01e62-e588-49cb-8023-5ecf3a89da49
    status: accepted
    candidate_group_id: 98ac7c83-2b12-4ed8-ab9d-f08093fee490
    evidence:
      source: deep
  scope:
    root: crates/ruff_python_formatter
    paths:
      - src/**
---

# Adoption of ruff_python_ast::AnyNodeRef for Heterogeneous AST Node Referencing: Formatters Comment Handlers Not Allocate Syntax

Scope: applies to `crates/ruff_python_formatter/src/**`.

These rules are ALWAYS ACTIVE for:
- Formatting implementations and comment placement handlers within the syntax tree formatting subsystem.
- Modules performing cross-node identity comparison, trivia correlation, or generic enclosing-node queries.

### Rules

- **R-A2B01E62-001** MUST_NOT: Formatters and comment handlers MUST_NOT allocate syntax nodes on the heap solely to achieve polymorphic node reference or identity comparison.

### Verify

- Discover the workspace build tool from repository manifests and run the test suite for the formatting and comment subsystems.
- Execute the repository static analysis and linting verification entry points to validate node reference usage compliance.

**Accept when:**

- All unit and integration tests across AST formatting and comment placement modules pass without regression.
- Comment mapping and node equality checks correctly resolve references for all supported syntax node variants.

<enforcement>
Claude Code MUST NOT skip or defer verification.
- Verified by: Continuous integration pipelines executing workspace compilation and test suites.
- Verified by: Code review verifying that cross-cutting node operations consume ruff_python_ast::AnyNodeRef.
- Violation handling: Pull requests introducing raw pointers or dynamic trait objects for AST node representation are blocked from merging.
- Violation handling: Violations identified during code review or automated checks require refactoring to use the standard node reference type.
- Exception process: Exceptions require review and approval from core subsystem maintainers with documented performance justification.
</enforcement>
