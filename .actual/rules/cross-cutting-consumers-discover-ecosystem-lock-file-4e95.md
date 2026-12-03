---
version: 2
name: cross-cutting-consumers-discover-ecosystem-lock-file-4e95
description: "Adoption of serde_json for Jupyter Notebook Document Parsing, Validation, and Serialization: Consumers Discover Ecosystem Lock File Verify"
metadata:
  actual:
    adr_id: 4e950459-fe25-486f-851b-2533f8cd7d54
    status: accepted
    candidate_group_id: 80edaee6-f1aa-45f7-9b85-faf123454229
    evidence:
      source: deep
  scope:
    root: crates/ruff_notebook
    paths:
      - src/**
---

# Adoption of serde_json for Jupyter Notebook Document Parsing, Validation, and Serialization: Consumers Discover Ecosystem Lock File Verify

Scope: applies to `crates/ruff_notebook/src/**`.

These rules are ALWAYS ACTIVE for:
- Modules handling notebook file reading, source code extraction, cell indexing, and document serialization.
- Domain models representing Jupyter notebook schemas and cell contents.

### Rules

- **R-4E950459-001** MUST: Consumers MUST discover the ecosystem lock file and verify the exact resolved version of serde_json and related serialization libraries prior to implementation.

### Verify

- Discover the workspace test execution script from repository configuration and execute test suites targeting notebook parsing and serialization modules.
- Discover and run the project code verification and quality checks to confirm serialization contracts conform to workspace standards.

**Accept when:**

- All unit and integration tests for notebook parsing, cell extraction, and round-trip serialization pass without schema errors.
- Error mapping correctly differentiates malformed JSON payloads from schema validation failures across test fixtures.

<enforcement>
Claude Code MUST NOT skip or defer verification.
- Verified by: Automated unit and round-trip tests executed in continuous integration pipelines.
- Verified by: Architectural and peer code reviews for notebook ingestion and serialization paths.
- Violation handling: Pull requests attempting manual JSON string manipulation or unverified schema traversal will be blocked during review.
- Exception process: Exceptions require documented justification demonstrating why strongly typed serialization cannot represent the target data structure, reviewed and approved by the core engineering team.
</enforcement>
