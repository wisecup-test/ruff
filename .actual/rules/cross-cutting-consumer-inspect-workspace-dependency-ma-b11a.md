---
version: 2
name: cross-cutting-consumer-inspect-workspace-dependency-ma-b11a
description: "Adoption of lsp_server for Protocol Error Handling and Server API Handlers: Consumer Inspect Workspace Dependency Manifest Repository"
metadata:
  actual:
    adr_id: b11adeef-e8a9-4a62-ba54-6303ce09ad87
    status: accepted
    candidate_group_id: 17141b1d-2f0d-40c8-a965-d2e883d27d9d
    evidence:
      source: deep
  scope:
    root: crates/ty_server
    paths:
      - src/server/api/**
---

# Adoption of lsp_server for Protocol Error Handling and Server API Handlers: Consumer Inspect Workspace Dependency Manifest Repository

Scope: applies to `crates/ty_server/src/server/api/**`.

These rules are ALWAYS ACTIVE for:
- Implementation of Language Server Protocol request handlers and notification consumers within the server API layer.
- Error conversion, session mutation, and diagnostic publishing associated with text document and notebook document lifecycle events.

### Rules

- **R-B11ADEEF-001** MUST: The consumer MUST inspect the workspace dependency manifest and repository lock artifact to resolve the exact locked version of lsp_server before declaring handler dependencies.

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
