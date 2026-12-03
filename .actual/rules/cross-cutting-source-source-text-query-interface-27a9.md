---
version: 2
name: cross-cutting-source-source-text-query-interface-27a9
description: "ruff_db::source::source_text Query Interface Adoption: Callers Ruff Source Text Utilize Borrowed"
metadata:
  actual:
    adr_id: 27a918ba-213b-421a-ab48-705c25b322f9
    status: accepted
    candidate_group_id: c70c2106-d087-4074-a8b5-462186e65aa0
    evidence:
      source: deep
  scope:
    root: crates/ty_server
    paths:
      - src/server/api/**
---

# ruff_db::source::source_text Query Interface Adoption: Callers Ruff Source Text Utilize Borrowed

Scope: applies to `crates/ty_server/src/server/api/**`.

These rules are ALWAYS ACTIVE for:
- All language server request handlers and API endpoints requiring document content access.
- Background diagnostic computation routines and syntax analysis workers.

### Rules

- **R-27A918BA-001** SHOULD: Callers of `ruff_db::source::source_text` SHOULD utilize borrowed views such as `std::borrow::Cow` to minimize heap allocations during lexical analysis and range computations.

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
