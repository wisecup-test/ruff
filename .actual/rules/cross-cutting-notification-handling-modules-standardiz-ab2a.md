---
version: 2
name: cross-cutting-notification-handling-modules-standardiz-ab2a
description: "lsp_server ErrorCode Adoption for Protocol Notification Handling: Notification Handling Modules Standardize Protocol Error"
metadata:
  actual:
    adr_id: ab2ab0bf-6cfd-4ce1-83b0-c0b173f1dc90
    status: accepted
    candidate_group_id: bedafa8a-99f0-4ae6-a3ce-aa7e23d08e6d
    evidence:
      source: deep
  scope:
    root: crates/ty_server
    paths:
      - src/server/api/notifications/**
---

# lsp_server ErrorCode Adoption for Protocol Notification Handling: Notification Handling Modules Standardize Protocol Error

Scope: applies to `crates/ty_server/src/server/api/notifications/**`.

These rules are ALWAYS ACTIVE for:
- All notification handling routines managing client document and notebook events in the language server.
- Components translating internal session failure states into protocol-level error responses.

### Rules

- **R-AB2AB0BF-001** MUST: Notification handling modules MUST standardize protocol error representation on `lsp_server::ErrorCode` for all protocol-level error signaling.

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
