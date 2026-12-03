---
version: 2
name: cross-cutting-data-structures-exposing-python-language-9e16
description: "ruff_python_ast for Target Python Version Representation: Data Structures Exposing Python Language Configuration"
metadata:
  actual:
    adr_id: 9e162cac-98a8-4095-8cd8-3e0be2484f13
    status: accepted
    candidate_group_id: b8451964-9b37-4943-8607-a11a952b9c77
    evidence:
      source: deep
  scope:
    root: crates/ruff_graph
    paths:
      - src/**
---

# ruff_python_ast for Target Python Version Representation: Data Structures Exposing Python Language Configuration

Scope: applies to `crates/ruff_graph/src/**`.

These rules are ALWAYS ACTIVE for:
- All components responsible for module graph construction, database initialization, and static analysis settings.

### Rules

- **R-9E162CAC-001** SHOULD: Data structures exposing Python language configuration SHOULD derive standard traits to allow serialization and formatting in coordination with analysis settings contracts.

### Verify

- Discover and execute the repository compilation command to verify type compatibility across crate boundaries.
- Discover and run the project test suite targeting module graph and settings verification.

**Accept when:**

- All crate dependencies compile cleanly without type mismatch or unresolved symbol errors.
- Unit and integration tests exercising module database construction and analysis settings pass successfully.

<enforcement>
Claude Code MUST NOT skip or defer verification.
- Verified by: Automated continuous integration build checks verifying type compilation.
- Verified by: Static analysis linting and dependency boundary checks in continuous integration.
- Verified by: Peer code review verifying adherence to canonical data type usage across public APIs.
- Violation handling: Pull requests introducing redundant version types or bypassing ruff_python_ast::PythonVersion must be rejected until updated.
- Exception process: Exceptions must be submitted via architectural review and approved by crate maintainers with documented justification.
</enforcement>
