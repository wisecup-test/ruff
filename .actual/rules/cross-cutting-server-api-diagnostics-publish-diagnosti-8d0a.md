---
version: 2
name: cross-cutting-server-api-diagnostics-publish-diagnosti-8d0a
description: "Adopt crate::server::api::diagnostics::publish_diagnostics_if_needed for Document Notification Handlers: Notification Handlers Executing Diagnostic Synchronization Propagate"
metadata:
  actual:
    adr_id: 8d0ad801-72a8-427e-a77d-c98924a20e1a
    status: accepted
    candidate_group_id: 0df26432-8f5d-4aa7-938d-46734040e8d4
    evidence:
      source: deep
  scope:
    root: crates/ty_server
    paths:
      - src/server/api/notifications/**
---

# Adopt crate::server::api::diagnostics::publish_diagnostics_if_needed for Document Notification Handlers: Notification Handlers Executing Diagnostic Synchronization Propagate

Scope: applies to `crates/ty_server/src/server/api/notifications/**`.

These rules are ALWAYS ACTIVE for:
- Notification handlers responding to client document lifecycle events including opening, changing, and saving documents.
- Server API handlers managing document synchronization state within active client sessions.

### Rules

- **R-8D0AD801-001** MUST: Notification handlers executing diagnostic synchronization MUST propagate or map errors through the standard crate::server::Result return contract.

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
