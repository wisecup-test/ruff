---
version: 2
name: cross-cutting-protocol-request-handlers-decouple-data-5f13
description: "lsp_types Adoption for Language Server Protocol Request Handlers: Protocol Request Handlers Decouple Data Models"
metadata:
  actual:
    adr_id: 5f132037-78da-4902-a982-fb856ae620cd
    status: accepted
    candidate_group_id: 6076aeeb-62b7-4d6c-87b8-00e9bc1b28d4
    evidence:
      source: deep
  scope:
    root: crates/ty_server
    paths:
      - src/server/api/**
---

# lsp_types Adoption for Language Server Protocol Request Handlers: Protocol Request Handlers Decouple Data Models

Scope: applies to `crates/ty_server/src/server/api/**`.

These rules are ALWAYS ACTIVE for:
- Language server protocol request handler implementations and endpoint adapters.
- Data conversion utilities transforming internal query results into language server protocol response data.

### Rules

- **R-5F132037-001** MUST: Protocol request handlers MUST decouple protocol data models from internal compiler structures by passing an immutable session snapshot to internal query handlers and converting internal query results into protocol response items via explicit conversion functions.

### Verify

- Discover the project build and test orchestration commands from repository documentation and execute the automated test suite for server API request endpoints.
- Execute the repository code validation and type checking routines to confirm type adherence against protocol model contracts.

**Accept when:**

- All protocol endpoint test suites execute successfully with zero serialization or type compatibility failures.
- Repository static analysis and type checking routines pass without errors across all request handler modules.

<enforcement>
Claude Code MUST NOT skip or defer verification.
- Verified by: Automated continuous integration pipelines validating static typing, protocol schema adherence, and unit test pass rates.
- Verified by: Peer code reviews verifying that request handlers ingest protocol types and delegate through session snapshots.
- Violation handling: Pull requests introducing ad-hoc protocol definitions or bypassing session snapshot isolation will be blocked until refactored.
- Exception process: Exceptions for proprietary or experimental protocol methods require formal architectural review and documented protocol schema justification.
</enforcement>
