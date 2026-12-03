---
version: 2
name: cross-cutting-language-server-request-handlers-documen-241e
description: "PositionEncoding Module Adoption for Language Server Coordinate Translation: Language Server Request Handlers Document Synchronizers"
metadata:
  actual:
    adr_id: 241e4b21-6136-48df-8443-d1a81068b201
    status: accepted
    candidate_group_id: 5165c80a-4d8f-4fb1-b3bf-21ac0c1f10e7
    evidence:
      source: deep
  scope:
    root: crates/ty_server
    paths:
      - src/**
---

# PositionEncoding Module Adoption for Language Server Coordinate Translation: Language Server Request Handlers Document Synchronizers

Scope: applies to `crates/ty_server/src/**`.

These rules are ALWAYS ACTIVE for:
- Language server protocol request handlers and response builders that translate between protocol positions and database text offsets.
- Document management routines and text change application handlers that synchronize buffer contents with client edits.
- Capability negotiation workflows executed during language server session initialization.

### Rules

- **R-241E4B21-001** MUST: All language server request handlers, document synchronizers, and protocol conversion utilities MUST utilize the internal PositionEncoding module as the authoritative abstraction for translating client character positions into internal text offsets.

### Verify

- Execute the repository test suite via the build tool discovered from repository configuration to confirm position encoding translations pass all unit and integration checks.
- Run repository linter and static verification checks discovered from project metadata to ensure no direct raw offset calculations bypass the position encoding abstraction.

**Accept when:**

- All text document synchronization and incremental change test cases pass without offset drift across supported encodings.
- Language feature handlers accurately translate protocol locations to internal database file ranges under all negotiated encoding modes.

<enforcement>
Claude Code MUST NOT skip or defer verification.
- Verified by: Continuous integration test suites executing position conversion test scenarios across supported encodings.
- Verified by: Peer code review verifying all new protocol request handlers consume position encoding from active session state.
- Violation handling: Rejection of pull requests introducing manual character offset arithmetic or bypassing the centralized encoding abstraction.
- Violation handling: Build failure if text synchronization tests detect offset mismatches during document change application.
- Exception process: Submit an architectural exception request to the language server maintainers demonstrating why an isolated component must operate without coordinate translation awareness.
</enforcement>
