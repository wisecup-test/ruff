---
version: 2
name: cross-cutting-db-db-database-module-adoption-d382
description: "crate::db::Db Database Module Adoption: Server Runtime Protocol Request Handlers Use"
metadata:
  actual:
    adr_id: d382ac07-83cd-4ac6-b7e2-094481e1f0ab
    status: accepted
    candidate_group_id: 183eb343-d88f-4de3-8dd0-df79fe6c56d7
    evidence:
      source: deep
  scope:
    root: crates/ty_server
    paths:
      - src/**
---

# crate::db::Db Database Module Adoption: Server Runtime Protocol Request Handlers Use

Scope: applies to `crates/ty_server/src/**`.

These rules are ALWAYS ACTIVE for:
- Server lifecycle management, session orchestration, and protocol request handlers that query source text or semantic data.

### Rules

- **R-D382AC07-001** MUST: The server runtime and all protocol request handlers MUST use crate::db::Db as the primary database abstraction interface for accessing semantic, syntactic, and project metadata.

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
