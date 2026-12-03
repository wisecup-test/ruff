---
version: 2
name: cross-cutting-before-implementing-updating-components-8c0d
description: "Adoption of lsp_server for Protocol Communication and Lifecycle Management: Before Implementing Updating Components That Depend"
metadata:
  actual:
    adr_id: 8c0d1246-6dac-4f91-9c15-2b09da7fd2d9
    status: accepted
    candidate_group_id: 65069ed2-7242-4580-a847-9ebbf39e6e87
    evidence:
      source: deep
  scope:
    root: crates/ty_server
    paths:
      - src/**
---

# Adoption of lsp_server for Protocol Communication and Lifecycle Management: Before Implementing Updating Components That Depend

Scope: applies to `crates/ty_server/src/**`.

These rules are ALWAYS ACTIVE for:
- Language server connection management, lifecycle control, and main event loop coordination.
- Modules responsible for server initialization, request dispatch, and graceful shutdown.

### Rules

- **R-8C0D1246-001** MUST: Before implementing or updating components that depend on lsp_server, the consumer MUST inspect the repository dependency resolution lock artifact to identify the exact resolved version and verify API compatibility against the reference documentation for that version.

### Verify

- Discover and run the project test execution command targeting the language server test suite.
- Discover and execute the workspace static analysis and compile verification command to validate connection interface conformance.

**Accept when:**

- All test suites exercising language server initialization, request dispatch, and connection termination pass successfully.
- Static analysis and compiler checks succeed with zero diagnostics across server transport modules.

<enforcement>
Claude Code MUST NOT skip or defer verification.
- Verified by: Automated continuous integration checks executing repository test and lint pipelines.
- Verified by: Peer review verification ensuring new server features interface through the standardized connection boundary.
- Violation handling: Pull requests that bypass lsp_server::Connection for protocol communication are rejected.
- Violation handling: Direct transport framing additions outside the designated connection module must be refactored or reverted.
- Exception process: Architectural exception requests require submission of an architectural review request and approval from core server maintainers.
</enforcement>
