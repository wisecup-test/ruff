---
version: 2
name: cross-cutting-document-parsing-modules-not-expose-76c8
description: "Serde and Serde JSON for Structured Serialization: Document Parsing Modules Not Expose Raw"
metadata:
  actual:
    adr_id: 76c89c14-9cc4-48df-b653-ca433752deb9
    status: accepted
    candidate_group_id: 2e8878bd-ada1-43a2-b5bd-bd726ed351ee
    evidence:
      source: deep
  scope:
    root: crates/ruff_notebook
    paths:
      - src/**
---

# Serde and Serde JSON for Structured Serialization: Document Parsing Modules Not Expose Raw

Scope: applies to `crates/ruff_notebook/src/**`.

These rules are ALWAYS ACTIVE for:
- Document parsing, cell extraction, and notebook serialization components handling structured document formats.

### Rules

- **R-76C89C14-001** MUST_NOT: Document parsing modules MUST NOT expose raw serialization parser errors directly across public interface boundaries without mapping to domain error types.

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
