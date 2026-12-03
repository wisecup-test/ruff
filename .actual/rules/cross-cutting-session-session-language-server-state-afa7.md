---
version: 2
name: cross-cutting-session-session-language-server-state-afa7
description: "Adoption of crate::session::Session for Language Server State Coordination: Developers Discover Project Dependency Manifest Lock"
metadata:
  actual:
    adr_id: afa76452-36e7-4e26-b000-11a801ee0234
    status: accepted
    candidate_group_id: c8e43609-c693-463d-bc71-789d488644b2
    evidence:
      source: deep
  scope:
    root: crates/ty_server
    paths:
      - src/server/api/**
---

# Adoption of crate::session::Session for Language Server State Coordination: Developers Discover Project Dependency Manifest Lock

Scope: applies to `crates/ty_server/src/server/api/**`.

These rules are ALWAYS ACTIVE for:
- Language server protocol notification handlers implementing document, notebook, and workspace event processing.
- Language server protocol request handlers querying document state, diagnostics, or workspace configurations.

### Rules

- **R-AFA76452-001** MUST: Developers MUST discover the project dependency manifest and lock artifact to resolve exact locked dependency versions before integrating or upgrading external protocol support libraries.

### Verify

- Discover and run the project test suite across all server API notification and request handler modules.
- Discover and run the repository static analysis and linting checks to ensure handler signatures conform to session and result conventions.

**Accept when:**

- All unit and integration tests for notification and request handlers pass without errors.
- Handler functions take crate::session::Session or crate::session::DocumentSnapshot and return crate::server::Result consistently across the server API subsystem.

<enforcement>
Claude Code MUST NOT skip or defer verification.
- Verified by: Automated continuous integration build checks verifying compilation and test execution.
- Verified by: Peer code review auditing all new or modified protocol handler implementations for session state compliance.
- Violation handling: Pull requests introducing direct global state manipulation or non-conforming handler signatures will be blocked until refactored to use the session module.
- Exception process: Exceptions must be documented in an architectural review proposal and approved by the language server maintainers.
</enforcement>
