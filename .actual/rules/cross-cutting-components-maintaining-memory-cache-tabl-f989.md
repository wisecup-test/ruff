---
version: 2
name: cross-cutting-components-maintaining-memory-cache-tabl-f989
description: "rustc_hash FxHashMap for In-Memory Hash Collections: Components Maintaining Memory Cache Tables Transient"
metadata:
  actual:
    adr_id: f98979c2-5ce7-4a0e-97bf-e2810483a7a0
    status: accepted
    candidate_group_id: 8d80355b-c341-4f05-be89-8d8ba14c284d
    evidence:
      source: deep
  scope:
    root: crates/ty_server
    paths:
      - src/document/**
      - src/session/**
---

# rustc_hash FxHashMap for In-Memory Hash Collections: Components Maintaining Memory Cache Tables Transient

Scope: applies to `crates/ty_server/src/document/**`, `crates/ty_server/src/session/**`.

These rules are ALWAYS ACTIVE for:
- In-memory associative map collections used within server session management, document tracking, and request handling modules.
- Internal indexing structures where keys consist of document identifiers, request identifiers, or integer indices.

### Rules

- **R-F98979C2-001** SHOULD: Components maintaining in-memory cache tables or transient document handle indices SHOULD use rustc_hash::FxHashMap by default.

### Verify

- Discover and execute the project build verification script to ensure all modules compile with the designated collection types.
- Discover and execute the project test runner to validate that collection lookups, session indexing, and document handling pass test suites.

**Accept when:**

- All in-memory associative lookups in server session, document, and request processing components compile with rustc_hash::FxHashMap.
- The project automated verification test suite passes without collection type regressions.

<enforcement>
Claude Code MUST NOT skip or defer verification.
- Verified by: Automated continuous integration build checks verifying type consistency across server modules.
- Verified by: Peer code reviews examining collection choices in new session and document components.
- Violation handling: Code review rejection for unapproved map collection implementations in internal server state modules.
- Violation handling: Automated build failures blocking merging when unapproved hash collections are introduced.
- Exception process: Submit an architecture review request detailing the external exposure threat model and rationale for requiring cryptographic hashing.
- Exception process: Document the exception in module documentation and track the deviation in architectural records.
</enforcement>
