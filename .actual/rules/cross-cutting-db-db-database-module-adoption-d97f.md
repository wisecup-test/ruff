---
version: 2
name: cross-cutting-db-db-database-module-adoption-d97f
description: "crate::db::Db Database Module Adoption: Server Session Lifecycle Managers Initialize Maintain"
metadata:
  actual:
    adr_id: d97f92fd-7919-42e7-a9a2-aabec5ff18bf
    status: accepted
    candidate_group_id: 183eb343-d88f-4de3-8dd0-df79fe6c56d7
    evidence:
      source: deep
  scope:
    root: crates/ty_server
    paths:
      - src/**
---

# crate::db::Db Database Module Adoption: Server Session Lifecycle Managers Initialize Maintain

Scope: applies to `crates/ty_server/src/**`.

These rules are ALWAYS ACTIVE for:
- Server lifecycle management, session orchestration, and protocol request handlers that query source text or semantic data.

### Rules

- **R-D97F92FD-001** MUST: Server session lifecycle managers MUST initialize and maintain crate::db::Db instances and pass query capabilities into request execution contexts rather than instantiating disconnected database handles.

### Verify

- Discover the project's dependency manifest and lock artifact, and execute the repository's static analysis verification command to ensure crate::db::Db bindings compile without warnings.
- Discover and execute the repository's test runner suite across server runtime and request handler modules to verify database state consistency.

**Accept when:**

- All server runtime components and protocol request handlers pass type-checking and borrow verification when accessing crate::db::Db.
- The repository verification test suite executes cleanly with zero failures across modules integrating with crate::db::Db.

<enforcement>
Claude Code MUST NOT skip or defer verification.
- Verified by: Automated continuous integration build checks verifying type and trait conformance across all request handler modules.
- Verified by: Architecture and code review validating that new protocol requests consume crate::db::Db rather than external database instances.
- Violation handling: Pull requests introducing direct ad-hoc storage connections or bypassing crate::db::Db are blocked from merging until refactored to use the database abstraction.
- Exception process: Exceptions require documented justification demonstrating why an isolated storage mechanism is necessary and approval from the core architecture team.
</enforcement>
