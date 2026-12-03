---
version: 2
name: cross-cutting-database-initialization-contracts-accept-e458
description: "ruff_python_ast for Target Python Version Representation: Database Initialization Contracts Accepting Target Roots"
metadata:
  actual:
    adr_id: e458d515-0dce-434b-b1c3-67312fca8190
    status: accepted
    candidate_group_id: b8451964-9b37-4943-8607-a11a952b9c77
    evidence:
      source: deep
  scope:
    root: crates/ruff_graph
    paths:
      - src/**
---

# ruff_python_ast for Target Python Version Representation: Database Initialization Contracts Accepting Target Roots

Scope: applies to `crates/ruff_graph/src/**`.

These rules are ALWAYS ACTIVE for:
- All components responsible for module graph construction, database initialization, and static analysis settings.

### Rules

- **R-E458D515-001** SHOULD: Database initialization contracts accepting target roots SHOULD ingest ruff_python_ast::PythonVersion directly at constructor boundaries to prevent redundant dialect conversions.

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
