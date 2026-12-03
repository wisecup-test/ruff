---
version: 2
name: cross-cutting-db-query-database-interface-adoption-c37f
description: "ty_project::Db Query Database Interface Adoption: Ide Intelligence Operations Including Symbol Index"
metadata:
  actual:
    adr_id: c37fe1e7-0e63-4da7-8b10-705dd743601d
    status: accepted
    candidate_group_id: f946bc54-d447-40ee-9afa-82d65b378aa5
    evidence:
      source: deep
  scope:
    root: crates/ty_ide
    paths:
      - src/**
---

# ty_project::Db Query Database Interface Adoption: Ide Intelligence Operations Including Symbol Index

Scope: applies to `crates/ty_ide/src/**`.

These rules are ALWAYS ACTIVE for:
- All language server protocol and IDE feature submodules providing code actions, symbols, and diagnostics.
- Associated test modules validating editor features against in-memory source representations.

### Rules

- **R-C37FE1E7-001** MUST: IDE intelligence operations, including symbol index generation, symbol resolution, and code action diagnostics, MUST receive compiler and project state exclusively through the ty_project::Db trait interface.

### Verify

- Discover the repository test execution runner from project configuration and execute all IDE service test suites.
- Discover the repository static analysis and linting verification scripts to confirm trait interface adherence across IDE modules.

**Accept when:**

- All IDE capability unit and snapshot test suites pass successfully using in-memory database instances.
- All public IDE feature entry points accept ty_project::Db query abstractions and compile without direct file system access dependencies.

<enforcement>
Claude Code MUST NOT skip or defer verification.
- Verified by: Continuous integration test suites executing IDE feature tests against test database harnesses.
- Verified by: Automated static analysis and code review ensuring no unauthorized file I/O operations exist in IDE modules.
- Violation handling: Pull requests violating the trait abstraction or performing direct disk access will fail review and automated checks.
- Violation handling: Non-compliant code must be refactored to consume ty_project::Db before merging.
- Exception process: Submit an architectural exception request detailing why the feature cannot consume state via ty_project::Db.
- Exception process: Obtain explicit review approval from language tooling leads before introducing external state management.
</enforcement>
