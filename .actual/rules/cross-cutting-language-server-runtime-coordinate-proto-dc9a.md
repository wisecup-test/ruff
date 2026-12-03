---
version: 2
name: cross-cutting-language-server-runtime-coordinate-proto-dc9a
description: "Adoption of lsp_server for Protocol Communication and Lifecycle Management: Language Server Runtime Coordinate Protocol Transport"
metadata:
  actual:
    adr_id: dc9ad4a4-c57a-45c9-bab3-d1a25b49d94d
    status: accepted
    candidate_group_id: 65069ed2-7242-4580-a847-9ebbf39e6e87
    evidence:
      source: deep
  scope:
    root: crates/ty_server
    paths:
      - src/**
---

# Adoption of lsp_server for Protocol Communication and Lifecycle Management: Language Server Runtime Coordinate Protocol Transport

Scope: applies to `crates/ty_server/src/**`.

These rules are ALWAYS ACTIVE for:
- Language server connection management, lifecycle control, and main event loop coordination.
- Modules responsible for server initialization, request dispatch, and graceful shutdown.

### Rules

- **R-DC9AD4A4-001** MUST: The language server runtime MUST coordinate all protocol transport and message exchange lifecycle operations through lsp_server::Connection.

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
