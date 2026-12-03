---
version: 2
name: cross-cutting-server-api-diagnostics-publish-diagnosti-184f
description: "Adopt crate::server::api::diagnostics::publish_diagnostics_if_needed for Document Notification Handlers: Document Notification Handlers Modifying Lifecycle State"
metadata:
  actual:
    adr_id: 184f8625-5b60-4012-99a7-9b3774ee603c
    status: accepted
    candidate_group_id: 0df26432-8f5d-4aa7-938d-46734040e8d4
    evidence:
      source: deep
  scope:
    root: crates/ty_server
    paths:
      - src/server/api/notifications/**
---

# Adopt crate::server::api::diagnostics::publish_diagnostics_if_needed for Document Notification Handlers: Document Notification Handlers Modifying Lifecycle State

Scope: applies to `crates/ty_server/src/server/api/notifications/**`.

These rules are ALWAYS ACTIVE for:
- Notification handlers responding to client document lifecycle events including opening, changing, and saving documents.
- Server API handlers managing document synchronization state within active client sessions.

### Rules

- **R-184F8625-001** MUST: All document notification handlers modifying document lifecycle state MUST route diagnostic publication requests exclusively through crate::server::api::diagnostics::publish_diagnostics_if_needed.

### Verify

- Discover and run the project test suite to verify document notification handlers properly trigger diagnostic synchronization.
- Discover and execute the project compilation and static analysis checks to ensure all notification endpoints comply with the publish_diagnostics_if_needed signature and Result return requirements.

**Accept when:**

- All document notification handlers invoke publish_diagnostics_if_needed following document state mutation.
- The project test suite and static analysis checks pass with zero errors.

<enforcement>
Claude Code MUST NOT skip or defer verification.
- Verified by: Automated continuous integration checks executing the project test suite and static analysis.
- Verified by: Peer code review on all pull requests modifying server notification handlers.
- Violation handling: Pull requests omitting publish_diagnostics_if_needed in lifecycle notification handlers are blocked at review.
- Violation handling: Violations discovered in main branches must be rectified before subsequent release builds.
- Exception process: Exceptions require documented architectural justification and explicit approval from the server architecture maintainers.
</enforcement>
