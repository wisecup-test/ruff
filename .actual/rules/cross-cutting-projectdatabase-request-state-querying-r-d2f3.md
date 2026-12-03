---
version: 2
name: cross-cutting-projectdatabase-request-state-querying-r-d2f3
description: "Adoption of ty_project::ProjectDatabase for Request State Querying: Request Handling Implementations Utilize Borrowed References"
metadata:
  actual:
    adr_id: d2f32069-5cca-48a1-bbca-bf3011ea4835
    status: accepted
    candidate_group_id: 25c5f4f7-c45f-413a-80b5-f3268d28e485
    evidence:
      source: deep
  scope:
    root: crates/ty_server
    paths:
      - src/server/api/requests/**
---

# Adoption of ty_project::ProjectDatabase for Request State Querying: Request Handling Implementations Utilize Borrowed References

Scope: applies to `crates/ty_server/src/server/api/requests/**`.

These rules are ALWAYS ACTIVE for:
- Language server API request handlers servicing incoming client queries.
- Modules requiring read or query access to workspace project definitions and source files.

### Rules

- **R-D2F32069-001** SHOULD: Request handling implementations SHOULD utilize borrowed references from ty_project::ProjectDatabase snapshots to minimize memory allocations during read-only query evaluation.

### Verify

- Discover the workspace static analysis and test validation suite from repository configuration and execute all checks.
- Search request handling modules to verify that all project state queries reference ty_project::ProjectDatabase and that no raw file system reads are invoked.

**Accept when:**

- All request handling modules compile and pass automated test suites using ty_project::ProjectDatabase.
- Static inspection confirms no direct file system access or external state duplication occurs within request handlers.

<enforcement>
Claude Code MUST NOT skip or defer verification.
- Verified by: Automated continuous integration checks executing workspace compilation and test suites.
- Verified by: Peer code review verifying adherence to project database querying conventions.
- Violation handling: Pull requests bypassing ty_project::ProjectDatabase in request handlers will fail code review and be blocked from merging.
- Exception process: Exceptions require documented justification demonstrating why an isolated subsystem cannot interact with the project database, subject to architectural approval.
</enforcement>
