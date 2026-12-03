---
version: 2
name: cross-cutting-ide-feature-implementations-syntax-analy-c7e9
description: "Adoption of ruff_db for Query-Based Document and Syntax Modeling in IDE Services: Ide Feature Implementations Syntax Analysis Routines"
metadata:
  actual:
    adr_id: c7e958a4-7eb1-4203-a347-857080cb2468
    status: accepted
    candidate_group_id: 17202bfd-d929-46a9-ae81-45ccbefa8050
    evidence:
      source: deep
  scope:
    root: crates/ty_ide
    paths:
      - src/**
---

# Adoption of ruff_db for Query-Based Document and Syntax Modeling in IDE Services: Ide Feature Implementations Syntax Analysis Routines

Scope: applies to `crates/ty_ide/src/**`.

These rules are ALWAYS ACTIVE for:
- Implementation of IDE capabilities including folding ranges, inlay hints, code actions, and auto-imports.
- Syntax tree analysis and source position inspections within language server feature crates.

### Rules

- **R-C7E958A4-001** MUST: All IDE feature implementations and syntax analysis routines MUST access source text and parsed syntax trees exclusively through ruff_db database queries rather than performing direct filesystem reads or independent parsing passes.

### Verify

- Discover the workspace build and test execution directive from repository configuration artifacts and execute unit and integration test suites.
- Execute discovered repository static analysis checks to verify module dependency boundaries and query usage compliance.

**Accept when:**

- All IDE capability test suites pass, demonstrating deterministic retrieval of parsed modules and source text through database abstractions.
- No unauthorized filesystem reads or standalone parsing invocations exist within the language service modules.

<enforcement>
Claude Code MUST NOT skip or defer verification.
- Verified by: Automated continuous integration checks executing workspace test suites and snapshot assertions.
- Verified by: Static import analysis verifying that IDE modules depend on database query interfaces rather than direct file I/O utilities.
- Violation handling: Pull requests introducing direct disk reads or independent parser invocations in IDE crates will be blocked in code review and CI.
- Violation handling: Violating modules must be refactored to consume database query handles.
- Exception process: Submit an architectural review request detailing why an analysis routine cannot operate within the query database context.
- Exception process: Require sign-off from compiler and IDE infrastructure maintainers before introducing bypasses.
</enforcement>
