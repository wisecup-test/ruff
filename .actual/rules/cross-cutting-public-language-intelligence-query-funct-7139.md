---
version: 2
name: cross-cutting-public-language-intelligence-query-funct-7139
description: "ruff_db Library Adoption for Incremental Analysis and IDE Query State: Public Language Intelligence Query Functions Accept"
metadata:
  actual:
    adr_id: 7139633c-b0e8-448e-922f-8194e04b8a9c
    status: accepted
    candidate_group_id: 49c0079c-eeba-46ee-81b3-5739d1c8a709
    evidence:
      source: deep
  scope:
    root: crates/ty_ide
    paths:
      - src/**
---

# ruff_db Library Adoption for Incremental Analysis and IDE Query State: Public Language Intelligence Query Functions Accept

Scope: applies to `crates/ty_ide/src/**`.

These rules are ALWAYS ACTIVE for:
- All language intelligence query functions, semantic navigation handlers, and symbol search routines within the IDE services crate.
- Diagnostic annotation builders and source span mapping utilities that reference project files.

### Rules

- **R-7139633C-001** MUST: Public language intelligence query functions MUST accept a database reference implementing the Db trait rather than accessing ambient state or reading directly from storage systems.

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
