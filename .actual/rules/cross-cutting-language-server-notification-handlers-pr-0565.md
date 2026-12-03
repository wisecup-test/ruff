---
version: 2
name: cross-cutting-language-server-notification-handlers-pr-0565
description: "lsp_server ErrorCode Adoption for Protocol Notification Handling: Language Server Notification Handlers Preserve Document"
metadata:
  actual:
    adr_id: 0565a308-2bb2-46a3-aca1-d34d24d6f87f
    status: accepted
    candidate_group_id: bedafa8a-99f0-4ae6-a3ce-aa7e23d08e6d
    evidence:
      source: deep
  scope:
    root: crates/ty_server
    paths:
      - src/server/api/notifications/**
---

# lsp_server ErrorCode Adoption for Protocol Notification Handling: Language Server Notification Handlers Preserve Document

Scope: applies to `crates/ty_server/src/server/api/notifications/**`.

These rules are ALWAYS ACTIVE for:
- All notification handling routines managing client document and notebook events in the language server.
- Components translating internal session failure states into protocol-level error responses.

### Rules

- **R-0565A308-001** SHOULD: Language server notification handlers SHOULD preserve document synchronization integrity across document lifecycle transitions by isolating session state mutations from error code dispatch.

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
