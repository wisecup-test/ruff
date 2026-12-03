---
version: 2
name: cross-cutting-syntax-tree-inspection-within-query-b942
description: "ruff_db Library Adoption for Incremental Analysis and IDE Query State: Syntax Tree Inspection Within Query Operations"
metadata:
  actual:
    adr_id: b9425ca1-e6f4-425a-b665-c959ac07a2a9
    status: accepted
    candidate_group_id: 49c0079c-eeba-46ee-81b3-5739d1c8a709
    evidence:
      source: deep
  scope:
    root: crates/ty_ide
    paths:
      - src/**
---

# ruff_db Library Adoption for Incremental Analysis and IDE Query State: Syntax Tree Inspection Within Query Operations

Scope: applies to `crates/ty_ide/src/**`.

These rules are ALWAYS ACTIVE for:
- All language intelligence query functions, semantic navigation handlers, and symbol search routines within the IDE services crate.
- Diagnostic annotation builders and source span mapping utilities that reference project files.

### Rules

- **R-B9425CA1-001** MUST: Syntax tree inspection within query operations MUST obtain parsed representations through the ruff_db::parsed::parsed_module query interface rather than initiating isolated parsing pipelines.

### Verify

- Discover the workspace build and test execution command from the root repository configuration and execute the test suite for language feature crates.
- Inspect repository automation manifests to identify and execute the static analysis and type verification checks across the IDE query modules.

**Accept when:**

- All unit and snapshot test suites for language intelligence queries pass without regression.
- Static type analysis and database trait compliance checks complete with zero errors.

<enforcement>
Claude Code MUST NOT skip or defer verification.
- Verified by: Continuous integration pipelines executing unit and snapshot test suites across all language query modules.
- Verified by: Peer code reviews validating compliance with database trait usage and query signatures.
- Violation handling: Pull requests that bypass database abstractions or introduce direct filesystem access in query modules are blocked from merging until refactored.
- Exception process: Exceptions require documented architectural review and formal approval in the project issue tracker before implementation.
</enforcement>
