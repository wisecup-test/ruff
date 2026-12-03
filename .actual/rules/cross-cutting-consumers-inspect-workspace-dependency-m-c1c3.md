---
version: 2
name: cross-cutting-consumers-inspect-workspace-dependency-m-c1c3
description: "Adoption of ruff_db for Query-Based Document and Syntax Modeling in IDE Services: Consumers Inspect Workspace Dependency Manifest Repository"
metadata:
  actual:
    adr_id: c1c32072-e421-4ea9-83d1-f2d47b0f86c9
    status: accepted
    candidate_group_id: 17202bfd-d929-46a9-ae81-45ccbefa8050
    evidence:
      source: deep
  scope:
    root: crates/ty_ide
    paths:
      - src/**
---

# Adoption of ruff_db for Query-Based Document and Syntax Modeling in IDE Services: Consumers Inspect Workspace Dependency Manifest Repository

Scope: applies to `crates/ty_ide/src/**`.

These rules are ALWAYS ACTIVE for:
- Implementation of IDE capabilities including folding ranges, inlay hints, code actions, and auto-imports.
- Syntax tree analysis and source position inspections within language server feature crates.

### Rules

- **R-C1C32072-001** MUST: Consumers MUST inspect the workspace dependency manifest and repository resolution artifact to verify the locked version of the database crate before implementing or modifying database query integrations.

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
