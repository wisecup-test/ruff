---
version: 2
name: cross-cutting-session-client-client-language-server-b01c
description: "Adoption of crate::session::client::Client for Language Server Client Interactions: Before Integrating Updating Any Versioned External"
metadata:
  actual:
    adr_id: b01cb278-69cf-4136-9625-4b333189a4a1
    status: accepted
    candidate_group_id: 0ee7d464-1b4f-4a59-9645-98dbbde8db7f
    evidence:
      source: deep
  scope:
    root: crates/ty_server
    paths:
      - src/server/**
---

# Adoption of crate::session::client::Client for Language Server Client Interactions: Before Integrating Updating Any Versioned External

Scope: applies to `crates/ty_server/src/server/**`.

These rules are ALWAYS ACTIVE for:
- All language server protocol request handlers and notification handlers.
- Scheduled background tasks and work progress reporting mechanisms.
- Session state lifecycle management and snapshot generation routines.

### Rules

- **R-B01CB278-001** MUST: Before integrating or updating any versioned external dependencies that interact with client session lifecycles, developers MUST inspect the repository lock artifact to determine the exact resolved dependency version.

### Verify

- Discover the workspace verification script or test runner from repository configuration and execute the suite.
- Run static analysis and trait implementation checks using the repository verification harness.

**Accept when:**

- All request handlers and notification handlers dispatch client messages exclusively through crate::session::client::Client.
- The discovered repository test and verification harness completes with zero errors.

<enforcement>
Claude Code MUST NOT skip or defer verification.
- Verified by: Automated continuous integration pipeline running full test and lint suites.
- Verified by: Peer code review verifying adherence to handler traits and client abstraction usage.
- Violation handling: Pull requests bypassing the client module or directly manipulating transport channels will be blocked from merging.
- Exception process: Exceptions require documented architectural approval and justification detailing why the standardized client module cannot support the required transport behavior.
</enforcement>
