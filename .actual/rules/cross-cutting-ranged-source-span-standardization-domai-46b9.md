---
version: 2
name: cross-cutting-ranged-source-span-standardization-domai-46b9
description: "ruff_text_size::Ranged Source Span Standardization: Domain Structures Representing Syntactical Elements Diagnostics"
metadata:
  actual:
    adr_id: 46b94650-b4be-444a-8b32-39f29384981c
    status: accepted
    candidate_group_id: ed76fb0a-bd3d-4133-8b5e-5487be48f6d8
    evidence:
      source: deep
  scope:
    root: crates/ty_server
    paths:
      - src/server/api/**
---

# ruff_text_size::Ranged Source Span Standardization: Domain Structures Representing Syntactical Elements Diagnostics

Scope: applies to `crates/ty_server/src/server/api/**`.

These rules are ALWAYS ACTIVE for:
- Language server API request handlers, diagnostics reporting, and code action services.
- Data structures representing source code spans, text selections, and modification ranges.

### Rules

- **R-46B94650-001** MUST: Domain structures representing syntactical elements, diagnostics, and code modifications MUST implement ruff_text_size::Ranged rather than maintaining ad-hoc integer offset pairs.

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
