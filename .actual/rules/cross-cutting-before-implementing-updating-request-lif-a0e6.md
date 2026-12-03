---
version: 2
name: cross-cutting-before-implementing-updating-request-lif-a0e6
description: "lsp_server Adoption for Request Identification and Lifecycle Management: Before Implementing Updating Request Lifecycle Handling"
metadata:
  actual:
    adr_id: a0e64d30-25ac-4a9d-8f5d-b82b94eaa07b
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

# lsp_server Adoption for Request Identification and Lifecycle Management: Before Implementing Updating Request Lifecycle Handling

Scope: applies to `crates/ty_server/src/server/**`, `crates/ty_server/src/session/**`.

These rules are ALWAYS ACTIVE for:
- Incoming Language Server Protocol client requests and cancellations processed within the server subsystem.
- Session request queues, task scheduler definitions, and asynchronous API request handlers.

### Rules

- **R-A0E64D30-001** MUST: Before implementing or updating request lifecycle handling, consumers MUST discover the repository dependency resolution artifact to verify the locked version of the adopted protocol library and consult the documentation for that resolved version.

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
