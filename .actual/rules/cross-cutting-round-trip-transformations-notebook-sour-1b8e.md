---
version: 2
name: cross-cutting-round-trip-transformations-notebook-sour-1b8e
description: "Adoption of serde_json for Jupyter Notebook Document Parsing, Validation, and Serialization: Round Trip Transformations Notebook Source Code"
metadata:
  actual:
    adr_id: 1b8e627a-1047-4a5d-ba40-190f2a522be2
    status: accepted
    candidate_group_id: 80edaee6-f1aa-45f7-9b85-faf123454229
    evidence:
      source: deep
  scope:
    root: crates/ruff_notebook
    paths:
      - src/**
---

# Adoption of serde_json for Jupyter Notebook Document Parsing, Validation, and Serialization: Round Trip Transformations Notebook Source Code

Scope: applies to `crates/ruff_notebook/src/**`.

These rules are ALWAYS ACTIVE for:
- Modules handling notebook file reading, source code extraction, cell indexing, and document serialization.
- Domain models representing Jupyter notebook schemas and cell contents.

### Rules

- **R-1B8E627A-001** SHOULD: Round-trip transformations of notebook source code SHOULD preserve cell-level source text offsets and newline boundaries across serialization operations.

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
