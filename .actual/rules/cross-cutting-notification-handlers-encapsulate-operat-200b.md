---
version: 2
name: cross-cutting-notification-handlers-encapsulate-operat-200b
description: "lsp_server ErrorCode Adoption for Protocol Notification Handling: Notification Handlers Encapsulate Operation Outcomes Within"
metadata:
  actual:
    adr_id: 200bab7f-7da1-4c58-8b28-32836a76b329
    status: accepted
    candidate_group_id: bedafa8a-99f0-4ae6-a3ce-aa7e23d08e6d
    evidence:
      source: deep
  scope:
    root: crates/ty_server
    paths:
      - src/server/api/notifications/**
---

# lsp_server ErrorCode Adoption for Protocol Notification Handling: Notification Handlers Encapsulate Operation Outcomes Within

Scope: applies to `crates/ty_server/src/server/api/notifications/**`.

These rules are ALWAYS ACTIVE for:
- All notification handling routines managing client document and notebook events in the language server.
- Components translating internal session failure states into protocol-level error responses.

### Rules

- **R-200BAB7F-001** MUST: Notification handlers MUST encapsulate operation outcomes within the internal result abstraction mapping into `lsp_server::ErrorCode` when protocol failure states occur.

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
