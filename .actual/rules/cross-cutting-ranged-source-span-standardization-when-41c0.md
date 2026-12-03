---
version: 2
name: cross-cutting-ranged-source-span-standardization-when-41c0
description: "ruff_text_size::Ranged Source Span Standardization: When Translating Between Internal Text Offsets"
metadata:
  actual:
    adr_id: 41c0ab21-2fcf-4567-adf4-abfbf75e7c8d
    status: accepted
    candidate_group_id: ed76fb0a-bd3d-4133-8b5e-5487be48f6d8
    evidence:
      source: deep
  scope:
    root: crates/ty_server
    paths:
      - src/server/api/**
---

# ruff_text_size::Ranged Source Span Standardization: When Translating Between Internal Text Offsets

Scope: applies to `crates/ty_server/src/server/api/**`.

These rules are ALWAYS ACTIVE for:
- Language server API request handlers, diagnostics reporting, and code action services.
- Data structures representing source code spans, text selections, and modification ranges.

### Rules

- **R-41C0AB21-001** SHOULD: When translating between internal text offsets and protocol-level line and column coordinates, consumers SHOULD use ruff_text_size::Ranged bounds in conjunction with dedicated source indexing abstractions.

### Verify

- ${PROJECT_TEST_RUNNER:-test} --package ${SERVER_PACKAGE_NAME:-server}
- ${PROJECT_LINTER:-lint} --check ${SERVER_SOURCE_DIR:-server}

**Accept when:**

- All server endpoint tests pass without range out-of-bounds panics or coordinate offset calculation discrepancies.
- Type checking verifies that all domain structures representing source code spans implement ruff_text_size::Ranged.

<enforcement>
Claude Code MUST NOT skip or defer verification.
- Verified by: Static analysis and type checking during continuous integration pipeline execution.
- Verified by: Mandatory architectural peer review on all modifications touching server API endpoints and source range abstractions.
- Violation handling: Pull requests introducing raw primitive offset calculations or bypassing ruff_text_size::Ranged must be blocked until refactored.
- Exception process: Exceptions must be documented in code with an explicit rationale and approved by server module maintainers.
</enforcement>
