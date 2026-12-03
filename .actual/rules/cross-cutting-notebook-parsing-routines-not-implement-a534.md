---
version: 2
name: cross-cutting-notebook-parsing-routines-not-implement-a534
description: "Adoption of serde_json for Jupyter Notebook Document Parsing, Validation, and Serialization: Notebook Parsing Routines Not Implement Custom"
metadata:
  actual:
    adr_id: a534d325-d583-4601-b7a5-7fc82cd406aa
    status: accepted
    candidate_group_id: 80edaee6-f1aa-45f7-9b85-faf123454229
    evidence:
      source: deep
  scope:
    root: crates/ruff_notebook
    paths:
      - src/**
---

# Adoption of serde_json for Jupyter Notebook Document Parsing, Validation, and Serialization: Notebook Parsing Routines Not Implement Custom

Scope: applies to `crates/ruff_notebook/src/**`.

These rules are ALWAYS ACTIVE for:
- Modules handling notebook file reading, source code extraction, cell indexing, and document serialization.
- Domain models representing Jupyter notebook schemas and cell contents.

### Rules

- **R-A534D325-001** MUST_NOT: Notebook parsing routines MUST NOT implement custom JSON lexing or hand-rolled regular-expression parsing for document schema traversal.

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
