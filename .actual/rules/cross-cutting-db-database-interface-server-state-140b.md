---
version: 2
name: cross-cutting-db-database-interface-server-state-140b
description: "Adopt crate::Db Database Interface for Server State and Query Coordination: Before Introducing Modifying Code That Interacts"
metadata:
  actual:
    adr_id: 140b1728-1611-46d8-b7e3-23b7caf4bd37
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

# Adopt crate::Db Database Interface for Server State and Query Coordination: Before Introducing Modifying Code That Interacts

Scope: applies to `crates/ty_server/src/document/**`, `crates/ty_server/src/server/api/**`.

These rules are ALWAYS ACTIVE for:
- Server request handling endpoints that query workspace or project state.
- Document and range translation routines converting between protocol representations and internal file positions.

### Rules

- **R-140B1728-001** MUST: Before introducing or modifying code that interacts with versioned external protocol or database dependencies, developers MUST discover the dependency manifest and authoritative resolution lock artifact to verify the exact resolved version and validate API availability against documentation for that version.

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
