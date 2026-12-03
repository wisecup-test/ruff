---
version: 2
name: cross-cutting-developers-discover-project-dependency-m-20aa
description: "lsp_server ErrorCode Adoption for Protocol Notification Handling: Developers Discover Project Dependency Manifest Resolve"
metadata:
  actual:
    adr_id: 20aae1e4-32e5-476b-87ad-f0ea6780e93f
    status: accepted
    candidate_group_id: bedafa8a-99f0-4ae6-a3ce-aa7e23d08e6d
    evidence:
      source: deep
  scope:
    root: crates/ty_server
    paths:
      - src/server/api/notifications/**
---

# lsp_server ErrorCode Adoption for Protocol Notification Handling: Developers Discover Project Dependency Manifest Resolve

Scope: applies to `crates/ty_server/src/server/api/notifications/**`.

These rules are ALWAYS ACTIVE for:
- All notification handling routines managing client document and notebook events in the language server.
- Components translating internal session failure states into protocol-level error responses.

### Rules

- **R-20AAE1E4-001** MUST: Developers MUST discover the project dependency manifest and resolve the exact locked version of the `lsp_server` library before introducing or modifying protocol error code interactions.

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
