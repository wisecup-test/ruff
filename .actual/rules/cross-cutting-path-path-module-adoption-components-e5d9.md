---
version: 2
name: cross-cutting-path-path-module-adoption-components-e5d9
description: "std::path::Path Module Adoption: Components Inspecting Handling Filesystem Paths Utilize"
metadata:
  actual:
    adr_id: e5d9a265-bc35-4481-ac52-7b8a8b01b9f5
    status: accepted
    candidate_group_id: f68e9f11-cefd-4ee4-9c04-076576763ea1
    evidence:
      source: deep
  scope:
    root: crates/ruff_python_formatter
    paths:
      - src/**
---

# std::path::Path Module Adoption: Components Inspecting Handling Filesystem Paths Utilize

Scope: applies to `crates/ruff_python_formatter/src/**`.

These rules are ALWAYS ACTIVE for:
- Modules defining public contracts for filesystem path resolution and configuration options.
- Entrypoint modules coordinating input file traversal and path inspection.

### Rules

- **R-E5D9A265-001** MUST: Components inspecting or handling filesystem paths MUST utilize std::path::Path references rather than string representations for path contracts.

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
