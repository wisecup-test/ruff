---
version: 2
name: cross-cutting-db-database-interface-server-state-6821
description: "Adopt crate::Db Database Interface for Server State and Query Coordination: Request Handlers Document Translation Functions Not"
metadata:
  actual:
    adr_id: 68211380-9e7b-414b-b2f1-8a15e5b4255b
    status: accepted
    candidate_group_id: 65f32983-229b-4afe-94ab-52319d60d29e
    evidence:
      source: deep
  scope:
    root: crates/ty_server
    paths:
      - src/document/**
      - src/server/api/**
---

# Adopt crate::Db Database Interface for Server State and Query Coordination: Request Handlers Document Translation Functions Not

Scope: applies to `crates/ty_server/src/document/**`, `crates/ty_server/src/server/api/**`.

These rules are ALWAYS ACTIVE for:
- Server request handling endpoints that query workspace or project state.
- Document and range translation routines converting between protocol representations and internal file positions.

### Rules

- **R-68211380-001** MUST_NOT: Request handlers and document translation functions MUST NOT instantiate or access concrete workspace database structures directly outside of the crate::Db boundary.

### Verify

- Discover the workspace verification script from the repository configuration and execute the full test suite to validate database query interactions.
- Discover and run the project static analysis and linting verification commands to check trait compliance across server endpoint modules.

**Accept when:**

- All document range translation and symbol query handlers compile against crate::Db without referencing concrete database implementations.
- Automated test suites pass across document translation and server request handler modules.

<enforcement>
Claude Code MUST NOT skip or defer verification.
- Verified by: Automated continuous integration checks running repository build and test targets.
- Verified by: Peer code review confirming request handlers and document converters consume crate::Db exclusively.
- Violation handling: Pull requests introducing direct concrete database dependencies or bypassing crate::Db are blocked until refactored to trait interfaces.
- Exception process: Exceptions require approval from the language server architecture owners via tracked architectural review.
</enforcement>
