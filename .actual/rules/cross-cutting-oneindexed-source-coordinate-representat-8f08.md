---
version: 2
name: cross-cutting-oneindexed-source-coordinate-representat-8f08
description: "Adoption of ruff_source_file::OneIndexed for Source Coordinate Representation: Subsystems Not Represent One Based Source"
metadata:
  actual:
    adr_id: 8f084e02-6e76-494a-8c06-6f62f57cd767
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

# Adoption of ruff_source_file::OneIndexed for Source Coordinate Representation: Subsystems Not Represent One Based Source

Scope: applies to `crates/ty_server/src/document/**`, `crates/ty_server/src/server/api/**`.

These rules are ALWAYS ACTIVE for:
- Internal document abstractions, notebook cell indexing, and language server protocol request handlers calculating or converting one-based source coordinates.

### Rules

- **R-8F084E02-001** MUST_NOT: Subsystems MUST NOT represent one-based source coordinates using primitive integer types when transferring coordinate state across internal module boundaries.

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
