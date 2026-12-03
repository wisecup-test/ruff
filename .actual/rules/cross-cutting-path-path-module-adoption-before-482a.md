---
version: 2
name: cross-cutting-path-path-module-adoption-before-482a
description: "std::path::Path Module Adoption: Before Implementing Code That Relies Versioned"
metadata:
  actual:
    adr_id: 482a8794-156d-4550-89c5-551f5f53d0ec
    status: accepted
    candidate_group_id: f68e9f11-cefd-4ee4-9c04-076576763ea1
    evidence:
      source: deep
  scope:
    root: crates/ruff_python_formatter
    paths:
      - src/**
---

# std::path::Path Module Adoption: Before Implementing Code That Relies Versioned

Scope: applies to `crates/ruff_python_formatter/src/**`.

These rules are ALWAYS ACTIVE for:
- Modules defining public contracts for filesystem path resolution and configuration options.
- Entrypoint modules coordinating input file traversal and path inspection.

### Rules

- **R-482A8794-001** MUST: Before implementing code that relies on versioned library dependencies, the consumer MUST inspect the repository lock artifact to determine resolved versions in accordance with the lock-version grounding policy.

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
