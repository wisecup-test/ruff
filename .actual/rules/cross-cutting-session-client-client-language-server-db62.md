---
version: 2
name: cross-cutting-session-client-client-language-server-db62
description: "Adoption of crate::session::client::Client for Language Server Client Interactions: Message Handlers Not Bypass Crate Session"
metadata:
  actual:
    adr_id: db62b13b-efea-4a42-8354-6b9a4073b32e
    status: accepted
    candidate_group_id: 0ee7d464-1b4f-4a59-9645-98dbbde8db7f
    evidence:
      source: deep
  scope:
    root: crates/ty_server
    paths:
      - src/server/**
---

# Adoption of crate::session::client::Client for Language Server Client Interactions: Message Handlers Not Bypass Crate Session

Scope: applies to `crates/ty_server/src/server/**`.

These rules are ALWAYS ACTIVE for:
- All language server protocol request handlers and notification handlers.
- Scheduled background tasks and work progress reporting mechanisms.
- Session state lifecycle management and snapshot generation routines.

### Rules

- **R-DB62B13B-001** MUST_NOT: Message handlers MUST NOT bypass crate::session::client::Client by attempting direct transport writes, raw socket interactions, or unmanaged channel dispatches to the client.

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
