---
version: 2
name: cross-cutting-handlers-interacting-external-protocol-d-58ac
description: "Adoption of TextDocument Core Module for Document State Synchronization: Handlers Interacting External Protocol Dependencies Inspect"
metadata:
  actual:
    adr_id: 58acc520-1023-49b8-a80b-3d6587e70ddb
    status: accepted
    candidate_group_id: 974a2504-e743-47b1-b3fa-63b45ec76a8c
    evidence:
      source: deep
  scope:
    root: crates/ty_server
    paths:
      - src/server/api/notifications/**
---

# Adoption of TextDocument Core Module for Document State Synchronization: Handlers Interacting External Protocol Dependencies Inspect

Scope: applies to `crates/ty_server/src/server/api/notifications/**`.

These rules are ALWAYS ACTIVE for:
- Notification handlers within the language server API layer handling document open events.
- Document lifecycle modules managing in-memory text representation and notebook synchronization.

### Rules

- **R-58ACC520-001** MUST: Handlers interacting with external protocol dependencies MUST inspect the repository lock artifact to determine and verify the exact resolved dependency version prior to consuming protocol error codes.

### Verify

- Discover and run the repository build validation routine to verify type adherence for all notification handlers using TextDocument and server Result.
- Discover and execute the automated test runner targeting notification endpoints to validate document registration and diagnostic publishing.

**Accept when:**

- All notification handlers compile cleanly while binding document lifecycles to the TextDocument abstraction and the standardized server Result return type.
- Test suites verifying document open notifications for text and notebook document structures pass without regression.

<enforcement>
Claude Code MUST NOT skip or defer verification.
- Verified by: Automated continuous integration type checking validating strict adherence to the TextDocument abstraction and server Result signatures across all notification handlers.
- Verified by: Peer code review ensuring that new notification routes delegate state persistence to the canonical session and document models.
- Violation handling: Rejection of pull requests that introduce raw document string manipulation or non-standard result types within notification handlers.
- Violation handling: Static analysis diagnostics flagging unauthorized error construction bypassing the standard server Result abstraction.
- Exception process: Architectural review submission documented in an issue tracker describing why a specialized document format cannot conform to the TextDocument abstraction.
</enforcement>
