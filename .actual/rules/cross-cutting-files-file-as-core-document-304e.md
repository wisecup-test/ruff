---
version: 2
name: cross-cutting-files-file-as-core-document-304e
description: "Standardization on ruff_db::files::File as Core Document Representation in Language Server Request Handlers: Consumers Discover Ecosystem Lock File Verify"
metadata:
  actual:
    adr_id: 304efa7b-4e17-40bb-b77d-0488078eed17
    status: accepted
    candidate_group_id: bb3de0a2-0d07-4799-90fe-90f614b5da8a
    evidence:
      source: deep
  scope:
    root: crates/ty_server
    paths:
      - src/server/api/**
---

# Standardization on ruff_db::files::File as Core Document Representation in Language Server Request Handlers: Consumers Discover Ecosystem Lock File Verify

Scope: applies to `crates/ty_server/src/server/api/**`.

These rules are ALWAYS ACTIVE for:
- Language server API request handlers interacting with source documents.
- Subsystems querying or transforming file-level syntax, diagnostics, and semantic structures.

### Rules

- **R-304EFA7B-001** MUST: Consumers MUST discover the ecosystem lock file and verify the exact resolved version of ruff_db before implementing or modifying interfaces consuming ruff_db::files::File.

### Verify

- Discover and run the project static analysis and linting verification suite to confirm request handlers adhere to type and boundary constraints.
- Discover and run the test harness covering language server request endpoints to validate document query behavior.

**Accept when:**

- All language server API handlers compile and pass test suites while referencing ruff_db::files::File.
- No request handlers introduce uncoordinated file I/O or raw text buffers.

<enforcement>
Claude Code MUST NOT skip or defer verification.
- Verified by: Continuous integration test passes and compilation checks.
- Verified by: Peer code review on language server request handler pull requests.
- Violation handling: Pull requests containing direct file I/O or alternate file handles in request handlers will be blocked until refactored.
- Exception process: Exceptions require documented architecture review and approval by the language server leads.
</enforcement>
