---
version: 2
name: cross-cutting-checkers-ast-checker-module-before-5560
description: "crate::checkers::ast::Checker Module: Before Writing Modifying Code That Interacts"
metadata:
  actual:
    adr_id: 55607bc9-8ab6-4255-b8f1-6e9e0ce9f488
    status: accepted
    candidate_group_id: 83221c62-911d-49b2-938d-374688a18eac
    evidence:
      source: deep
  scope:
    root: crates/ruff_linter
    paths:
      - src/**
---

# crate::checkers::ast::Checker Module: Before Writing Modifying Code That Interacts

Scope: applies to `crates/ruff_linter/src/**`.

These rules are ALWAYS ACTIVE for:
- Rule implementation modules executing syntactic or semantic analysis on abstract syntax trees.
- Diagnostic reporting routines emitting violations during checker passes.

### Rules

- **R-55607BC9-001** MUST: Before writing or modifying code that interacts with external dependencies supporting the checker module, the consumer MUST inspect the repository lock or resolution artifact to determine the exact resolved dependency version and verify that invoked APIs exist in that documentation.

### Verify

- Discover the workspace static analysis and test runner scripts from the project manifest and execute them against all rule components.
- Execute the repository verification suite to confirm that all rule modules pass type checking and conform to checker module integration contracts.

**Accept when:**

- All rule modules compile successfully and interface with crate::checkers::ast::Checker without unresolved references.
- All rule verification tests pass with accurate diagnostic span emission and semantic model resolution.

<enforcement>
Claude Code MUST NOT skip or defer verification.
- Verified by: Continuous integration static analysis pipelines executing verification suites on pull requests.
- Verified by: Peer code review validating adherence to the checker context pattern in new rule implementations.
- Violation handling: Pull requests introducing independent AST traversals or uncoordinated semantic model instantiations will be blocked from merging.
- Violation handling: Direct raw node parsing in rule modules will require refactoring to utilize crate::checkers::ast::Checker.
- Exception process: Architectural review and written approval from subsystem maintainers documenting the necessity for independent traversal.
</enforcement>
