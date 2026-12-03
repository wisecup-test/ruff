---
version: 2
name: cross-cutting-checkers-ast-checker-module-rule-dfbc
description: "crate::checkers::ast::Checker Module: Rule Implementations Not Instantiate Independent Semantic"
metadata:
  actual:
    adr_id: dfbc16b9-e612-4d26-a546-cc964263246a
    status: accepted
    candidate_group_id: 83221c62-911d-49b2-938d-374688a18eac
    evidence:
      source: deep
  scope:
    root: crates/ruff_linter
    paths:
      - src/**
---

# crate::checkers::ast::Checker Module: Rule Implementations Not Instantiate Independent Semantic

Scope: applies to `crates/ruff_linter/src/**`.

These rules are ALWAYS ACTIVE for:
- Rule implementation modules executing syntactic or semantic analysis on abstract syntax trees.
- Diagnostic reporting routines emitting violations during checker passes.

### Rules

- **R-DFBC16B9-001** MUST_NOT: Rule implementations MUST NOT instantiate independent semantic models or trigger isolated syntax tree traversals outside the provided crate::checkers::ast::Checker context.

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
