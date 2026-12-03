---
version: 2
name: cross-cutting-subsystems-outside-server-connection-orc-4914
description: "Adoption of lsp_server for Protocol Communication and Lifecycle Management: Subsystems Outside Server Connection Orchestrator Not"
metadata:
  actual:
    adr_id: 49148a0e-c323-48b3-b556-09c80061d753
    status: accepted
    candidate_group_id: 65069ed2-7242-4580-a847-9ebbf39e6e87
    evidence:
      source: deep
  scope:
    root: crates/ty_server
    paths:
      - src/**
---

# Adoption of lsp_server for Protocol Communication and Lifecycle Management: Subsystems Outside Server Connection Orchestrator Not

Scope: applies to `crates/ty_server/src/**`.

These rules are ALWAYS ACTIVE for:
- Language server connection management, lifecycle control, and main event loop coordination.
- Modules responsible for server initialization, request dispatch, and graceful shutdown.

### Rules

- **R-49148A0E-001** MUST_NOT: Subsystems outside the server connection orchestrator MUST NOT establish independent protocol transport channels or bypass the primary connection instance.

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
