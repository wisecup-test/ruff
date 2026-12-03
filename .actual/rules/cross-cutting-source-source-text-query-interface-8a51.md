---
version: 2
name: cross-cutting-source-source-text-query-interface-8a51
description: "ruff_db::source::source_text Query Interface Adoption: Engineers Inspect Repository Lock Artifact Verify"
metadata:
  actual:
    adr_id: 8a5171ef-e23e-4e28-94d3-e3f46bf81917
    status: accepted
    candidate_group_id: c70c2106-d087-4074-a8b5-462186e65aa0
    evidence:
      source: deep
  scope:
    root: crates/ty_server
    paths:
      - src/server/api/**
---

# ruff_db::source::source_text Query Interface Adoption: Engineers Inspect Repository Lock Artifact Verify

Scope: applies to `crates/ty_server/src/server/api/**`.

These rules are ALWAYS ACTIVE for:
- All language server request handlers and API endpoints requiring document content access.
- Background diagnostic computation routines and syntax analysis workers.

### Rules

- **R-8A5171EF-001** MUST: Engineers MUST inspect the repository lock artifact to verify the exact resolved version of the database dependency before introducing or modifying callers of `ruff_db::source::source_text`.

### Verify

- Discover the workspace build and verification entrypoint from the repository manifest and execute the test suite covering server API handlers.
- Discover and run the workspace static analysis and linting checks to confirm compliance with query database source text access conventions.

**Accept when:**

- All language server request handler and diagnostic tests pass without regression.
- Static analysis confirms all source text access in server handlers routes through the database query interface without direct file reads.

<enforcement>
Claude Code MUST NOT skip or defer verification.
- Verified by: Automated architectural linting and dependency boundary checks in continuous integration.
- Verified by: Peer code review on all pull requests modifying server API handlers or document query logic.
- Violation handling: Pull requests introducing direct file I/O or bypassed text retrieval in server request handlers will be blocked by automated checks.
- Violation handling: Violations identified during code review must be refactored to use the standardized database source text query interface before merge.
- Exception process: Submit an architectural RFC outlining why the centralized database query interface cannot accommodate the specific document retrieval need.
- Exception process: Obtain written approval from server architecture maintainers before implementing alternative document retrieval mechanisms.
</enforcement>
