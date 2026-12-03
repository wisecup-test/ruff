---
version: 2
name: cross-cutting-oneindexed-source-coordinate-representat-3643
description: "Adoption of ruff_source_file::OneIndexed for Source Coordinate Representation: System Use Ruff Source File Oneindexed"
metadata:
  actual:
    adr_id: 364377dc-f349-47b9-91ff-fdbf345849bc
    status: accepted
    candidate_group_id: 35c99a11-6ad4-4dba-9cd6-20f80b8aa723
    evidence:
      source: deep
  scope:
    root: crates/ty_server
    paths:
      - src/document/**
      - src/server/api/**
---

# Adoption of ruff_source_file::OneIndexed for Source Coordinate Representation: System Use Ruff Source File Oneindexed

Scope: applies to `crates/ty_server/src/document/**`, `crates/ty_server/src/server/api/**`.

These rules are ALWAYS ACTIVE for:
- Internal document abstractions, notebook cell indexing, and language server protocol request handlers calculating or converting one-based source coordinates.

### Rules

- **R-364377DC-001** MUST: The system MUST use ruff_source_file::OneIndexed to represent and track one-based line and column source file coordinates across document modeling, semantic token generation, and server request handling.

### Verify

- Discover the project test runner from the workspace manifest and execute the test suite covering source file coordinates and language server handlers.
- Discover the workspace type checker and static analysis linters to verify absence of raw integer usage across internal coordinate boundaries.

**Accept when:**

- All unit and integration tests covering document indexing, completions, and semantic tokens execute cleanly.
- Workspace static analysis verifies that coordinate conversions occur exclusively at designated boundary layers.

<enforcement>
Claude Code MUST NOT skip or defer verification.
- Verified by: Automated workspace build and test execution in continuous integration.
- Verified by: Static analysis checks and peer code reviews for all boundary coordinate conversions.
- Violation handling: Pull requests introducing raw primitive integers for one-based source coordinates are rejected by automated checks or during peer review.
- Exception process: Exceptions require documented justification of performance-critical requirements and approval from the architecture team.
</enforcement>
