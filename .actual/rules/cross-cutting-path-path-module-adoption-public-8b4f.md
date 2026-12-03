---
version: 2
name: cross-cutting-path-path-module-adoption-public-8b4f
description: "std::path::Path Module Adoption: Public Contract Boundaries Accepting File Paths"
metadata:
  actual:
    adr_id: 8b4f736d-f187-44ba-99aa-7e4424c1e801
    status: accepted
    candidate_group_id: f68e9f11-cefd-4ee4-9c04-076576763ea1
    evidence:
      source: deep
  scope:
    root: crates/ruff_python_formatter
    paths:
      - src/**
---

# std::path::Path Module Adoption: Public Contract Boundaries Accepting File Paths

Scope: applies to `crates/ruff_python_formatter/src/**`.

These rules are ALWAYS ACTIVE for:
- Modules defining public contracts for filesystem path resolution and configuration options.
- Entrypoint modules coordinating input file traversal and path inspection.

### Rules

- **R-8B4F736D-001** SHOULD: Public contract boundaries accepting file paths SHOULD borrow std::path::Path instances rather than taking ownership of allocated path buffers.

### Verify

- Discover and execute the project compilation checks to verify type adherence for all std::path::Path boundaries.
- Discover and run the project test suite to validate cross-platform path behavior.

**Accept when:**

- All path-handling public functions accept std::path::Path references.
- Automated compilation and test execution passes without type errors.

<enforcement>
Claude Code MUST NOT skip or defer verification.
- Verified by: Automated continuous integration build checks verifying type signatures.
- Verified by: Peer code review examining public API signatures for path parameter conventions.
- Violation handling: Build failures on type incompatibility.
- Violation handling: Pull request rejection requiring replacement of string path parameters with std::path::Path references.
- Exception process: Submit an architectural review request documenting why raw string representations are required for specific external API integrations.
</enforcement>
