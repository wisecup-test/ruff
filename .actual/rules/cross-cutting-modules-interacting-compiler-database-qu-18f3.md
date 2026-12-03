---
version: 2
name: cross-cutting-modules-interacting-compiler-database-qu-18f3
description: "Adoption of ruff_db SystemPathBuf for System Path Representation: Modules Interacting Compiler Database Queries Document"
metadata:
  actual:
    adr_id: 18f3c99c-3751-4ef7-8f2d-69c60d24baff
    status: accepted
    candidate_group_id: b4e2bc25-068c-433e-9572-2facf9700322
    evidence:
      source: deep
  scope:
    root: crates/ty_server
    paths:
      - src/document/**
      - src/server/api/**
---

# Adoption of ruff_db SystemPathBuf for System Path Representation: Modules Interacting Compiler Database Queries Document

Scope: applies to `crates/ty_server/src/document/**`, `crates/ty_server/src/server/api/**`.

These rules are ALWAYS ACTIVE for:
- Language server modules handling document range calculations.
- Diagnostic reporting and error publishing interfaces.
- Subsystems interfacing with compiler database file and source abstractions.

### Rules

- **R-18F3C99C-001** MUST_NOT: Modules interacting with compiler database queries and document range mappings MUST NOT introduce unvalidated primitive string types as substitutes for ruff_db::system::SystemPathBuf.

### Verify

- Discover and execute the project verification pipeline to confirm all module compilation and type check requirements are satisfied.
- Execute the project test harness covering document range and diagnostic modules to verify path resolution behavior.

**Accept when:**

- The project build and verification pipeline succeeds without type errors or lint warnings regarding path abstractions.
- All automated tests covering document range resolution and diagnostics pass with correct SystemPathBuf handling.

<enforcement>
Claude Code MUST NOT skip or defer verification.
- Verified by: Automated static analysis and type checks within continuous integration pipelines.
- Verified by: Peer code review verifying adherence to database path abstractions.
- Violation handling: Static analysis failures during pipeline execution block merging.
- Violation handling: Code review rejection with instructions to adopt ruff_db system path primitives.
- Exception process: Submit an architecture variance proposal outlining why database-managed system path types cannot fulfill the subsystem requirements.
- Exception process: Obtain approval from architecture maintainers before introducing external path types across database boundaries.
</enforcement>
