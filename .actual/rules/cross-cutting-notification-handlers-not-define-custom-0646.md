---
version: 2
name: cross-cutting-notification-handlers-not-define-custom-0646
description: "lsp_server ErrorCode Adoption for Protocol Notification Handling: Notification Handlers Not Define Custom Hoc"
metadata:
  actual:
    adr_id: 064650fb-21a6-4be0-83e7-f4ce764a0840
    status: accepted
    candidate_group_id: bedafa8a-99f0-4ae6-a3ce-aa7e23d08e6d
    evidence:
      source: deep
  scope:
    root: crates/ty_server
    paths:
      - src/server/api/notifications/**
---

# lsp_server ErrorCode Adoption for Protocol Notification Handling: Notification Handlers Not Define Custom Hoc

Scope: applies to `crates/ty_server/src/server/api/notifications/**`.

These rules are ALWAYS ACTIVE for:
- All notification handling routines managing client document and notebook events in the language server.
- Components translating internal session failure states into protocol-level error responses.

### Rules

- **R-064650FB-001** MUST_NOT: Notification handlers MUST_NOT define custom ad-hoc error codes that bypass the established `lsp_server::ErrorCode` variants for protocol-level failures.

### Verify

- Discover the repository build script and run automated test suites covering language server notification handlers.
- Execute the repository static analysis and linting verification scripts to ensure error code usage adheres to architecture guidelines.

**Accept when:**

- Verification test suites confirm all notification handlers map failure conditions through the adopted protocol error type.
- Static analysis verifies absence of unhandled or raw error escapes across all notification handling routines.

<enforcement>
Claude Code MUST NOT skip or defer verification.
- Verified by: Continuous integration test suites executing notification handler test cases.
- Verified by: Peer code review verifying protocol error code mappings in all notification endpoints.
- Violation handling: Code introducing non-standard error types or bypassing protocol error code mapping will be blocked during review.
- Exception process: Exceptions require architecture review and documented justification submitted via the project issue tracker prior to implementation.
</enforcement>
