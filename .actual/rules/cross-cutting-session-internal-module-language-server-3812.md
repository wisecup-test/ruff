---
version: 2
name: cross-cutting-session-internal-module-language-server-3812
description: "Adopt crate::Session Internal Module for Language Server State and Lifecycle Management: Request Handlers Executing Lifecycle Transitions Including"
metadata:
  actual:
    adr_id: 3812cfa1-f724-4e6d-ac9f-c6483afb4bc3
    status: accepted
    candidate_group_id: 4da9aa19-dfe8-4a9e-bece-73900d4cfff2
    evidence:
      source: deep
  scope:
    root: crates/ty_server
    paths:
      - src/server/api/requests/**
      - src/session/**
---

# Adopt crate::Session Internal Module for Language Server State and Lifecycle Management: Request Handlers Executing Lifecycle Transitions Including

Scope: applies to `crates/ty_server/src/server/api/requests/**`, `crates/ty_server/src/session/**`.

These rules are ALWAYS ACTIVE for:
- Server API request handlers and client communication subsystems within the language server crate
- Subsystems coordinating session lifecycle, server shutdown, and active client session state

### Rules

- **R-3812CFA1-001** MUST: Request handlers executing lifecycle transitions, including shutdown requests, MUST coordinate directly with crate::Session to ensure orderly client channel termination and state finalization.

### Verify

- Discover and run the project static analysis and linting suite to confirm compliant usage of crate::Session across request handlers.
- Discover and execute the project automated test suite to validate session lifecycle management and client communication termination.

**Accept when:**

- All request handlers and client modules compile without warnings while referencing crate::Session according to architectural rules.
- Automated test suites pass successfully, verifying that server shutdown requests cleanly terminate client communication channels.

<enforcement>
Claude Code MUST NOT skip or defer verification.
- Verified by: Continuous integration automated test runs and compile-time type verification
- Verified by: Peer code review for all new request handler and session component modifications
- Violation handling: Code that accesses client transport or lifecycle state outside crate::Session is flagged during review and blocked from merge.
- Violation handling: Architectural violations identified in static analysis fail automated pipeline builds.
- Exception process: Submit an architectural change proposal detailing why a component requires direct transport access outside crate::Session.
- Exception process: Approval from lead server maintainers is required before introducing any out-of-band communication pathways.
</enforcement>
