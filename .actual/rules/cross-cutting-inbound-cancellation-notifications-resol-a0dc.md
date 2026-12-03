---
version: 2
name: cross-cutting-inbound-cancellation-notifications-resol-a0dc
description: "lsp_server Adoption for Request Identification and Lifecycle Management: Inbound Cancellation Notifications Resolve Cancel Active"
metadata:
  actual:
    adr_id: a0dceb1a-9742-43ca-873c-f5f4985c5a5d
    status: accepted
    candidate_group_id: be559db4-5c47-443d-97dc-24fae85e2d1c
    evidence:
      source: deep
  scope:
    root: crates/ty_server
    paths:
      - src/server/**
      - src/session/**
---

# lsp_server Adoption for Request Identification and Lifecycle Management: Inbound Cancellation Notifications Resolve Cancel Active

Scope: applies to `crates/ty_server/src/server/**`, `crates/ty_server/src/session/**`.

These rules are ALWAYS ACTIVE for:
- Incoming Language Server Protocol client requests and cancellations processed within the server subsystem.
- Session request queues, task scheduler definitions, and asynchronous API request handlers.

### Rules

- **R-A0DCEB1A-001** MUST: Inbound cancellation notifications MUST resolve and cancel active tasks by matching their associated lsp_server::RequestId in the session request queue.

### Verify

- Discover and execute the repository test runner targeting the language server request handling and session test suites.
- Discover and execute the repository static analysis and linting suite to verify protocol trait compliance.

**Accept when:**

- All asynchronous request traits, cancellation handlers, and task queues correlate requests using lsp_server::RequestId.
- Automated session and request verification suites confirm that cancellation notifications abort active tasks matching the request identifier.
- Static analysis and type verification suites pass without unresolved protocol identifier conversion warnings or type errors.

<enforcement>
Claude Code MUST NOT skip or defer verification.
- Verified by: Continuous integration test suites validating request scheduling and cancellation handling.
- Verified by: Static analysis checks ensuring no ad-hoc identifier wrapper types bypass protocol request handling traits.
- Verified by: Peer code review for all new request handler implementations.
- Violation handling: Pull requests introducing divergent request identifiers or bypassing request queue correlation will be rejected during review.
- Violation handling: Compilation or test failures in request dispatch and cancellation suites block automated merging.
- Exception process: Exceptions for non-protocol internal tasks must be submitted via an architectural review and documented with isolated queue boundaries.
</enforcement>
