---
version: 2
name: cross-cutting-projectdatabase-request-state-querying-c-e07d
description: "Adoption of ty_project::ProjectDatabase for Request State Querying: Consumers Inspect Workspace Dependency Resolution Artifact"
metadata:
  actual:
    adr_id: e07d5c0c-c8a6-47c0-8d8c-022eb47604e5
    status: accepted
    candidate_group_id: 25c5f4f7-c45f-413a-80b5-f3268d28e485
    evidence:
      source: deep
  scope:
    root: crates/ty_server
    paths:
      - src/server/api/requests/**
---

# Adoption of ty_project::ProjectDatabase for Request State Querying: Consumers Inspect Workspace Dependency Resolution Artifact

Scope: applies to `crates/ty_server/src/server/api/requests/**`.

These rules are ALWAYS ACTIVE for:
- Language server API request handlers servicing incoming client queries.
- Modules requiring read or query access to workspace project definitions and source files.

### Rules

- **R-E07D5C0C-001** MUST: Consumers MUST inspect the workspace dependency resolution artifact to verify that the active environment matches the exact resolved dependency version prior to using project database interfaces.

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
