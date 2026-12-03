---
version: 2
name: cross-cutting-when-converting-operational-failures-pro-4bec
description: "Adoption of lsp_server for Protocol Error Handling and Server API Handlers: When Converting Operational Failures Protocol Level"
metadata:
  actual:
    adr_id: 4bec093f-ad0b-4f5c-92fa-1c1da43d4d1a
    status: accepted
    candidate_group_id: 17141b1d-2f0d-40c8-a965-d2e883d27d9d
    evidence:
      source: deep
  scope:
    root: crates/ty_server
    paths:
      - src/server/api/**
---

# Adoption of lsp_server for Protocol Error Handling and Server API Handlers: When Converting Operational Failures Protocol Level

Scope: applies to `crates/ty_server/src/server/api/**`.

These rules are ALWAYS ACTIVE for:
- Implementation of Language Server Protocol request handlers and notification consumers within the server API layer.
- Error conversion, session mutation, and diagnostic publishing associated with text document and notebook document lifecycle events.

### Rules

- **R-4BEC093F-001** MUST: When converting operational failures into protocol-level errors, handlers MUST use lsp_server::ErrorCode to map error representations to standard protocol codes.

### Verify

- Discover the workspace build tool from the repository root manifest and run the primary test suite.
- Execute the workspace static analysis and linting verification scripts to validate protocol type compliance.

**Accept when:**

- All unit and integration tests for request handlers and notification consumers pass with zero failures.
- Static analysis checks confirm no raw protocol error structures are instantiated outside the designated API abstractions.

<enforcement>
Claude Code MUST NOT skip or defer verification.
- Verified by: Automated continuous integration pipeline executing compiler checks and test suites.
- Verified by: Peer code review verifying adherence to handler traits and result type usage.
- Violation handling: Pull requests introducing unmapped errors or custom response wrappers will be blocked by continuous integration.
- Violation handling: Non-compliant handlers must be refactored to return the standard result type and use protocol error codes.
- Exception process: Exceptions require documented architectural approval demonstrating why the standard protocol error model cannot accommodate the handler requirements.
</enforcement>
