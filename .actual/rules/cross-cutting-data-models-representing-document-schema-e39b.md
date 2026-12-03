---
version: 2
name: cross-cutting-data-models-representing-document-schema-e39b
description: "Serde and Serde JSON for Structured Serialization: Data Models Representing Document Schemas Cells"
metadata:
  actual:
    adr_id: e39b4a16-7245-44d3-b333-f86d851d29af
    status: accepted
    candidate_group_id: 2e8878bd-ada1-43a2-b5bd-bd726ed351ee
    evidence:
      source: deep
  scope:
    root: crates/ruff_notebook
    paths:
      - src/**
---

# Serde and Serde JSON for Structured Serialization: Data Models Representing Document Schemas Cells

Scope: applies to `crates/ruff_notebook/src/**`.

These rules are ALWAYS ACTIVE for:
- Document parsing, cell extraction, and notebook serialization components handling structured document formats.

### Rules

- **R-E39B4A16-001** MUST: Data models representing document schemas, cells, and metadata MUST implement serialization contracts through derived trait definitions.

### Verify

- # Discover repository test execution harness and run unit test suites covering document serialization
- # Execute round-trip validation tests to confirm bidirectional serialization integrity

**Accept when:**

- All unit and round-trip tests covering document serialization and deserialization pass without regression.
- Schema parsing errors correctly map to designated domain error variants without exposing raw underlying parser errors.

<enforcement>
Claude Code MUST NOT skip or defer verification.
- Verified by: Automated continuous integration test suites executing document parsing and round-trip verification tests.
- Verified by: Static code analysis and peer review ensuring domain models implement required serialization traits.
- Violation handling: Pull requests introducing manual document parsing or bypassing domain error mappings are blocked from merging.
- Violation handling: Violations identified in code reviews must be refactored to use standard serialization abstractions.
- Exception process: Submit an architectural request with technical justification demonstrating why standard serialization abstractions cannot satisfy performance or format constraints.
- Exception process: Obtain approval from module maintainers before introducing alternative document parsing mechanisms.
</enforcement>
