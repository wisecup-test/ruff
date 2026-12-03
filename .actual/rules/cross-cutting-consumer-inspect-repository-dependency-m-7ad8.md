---
version: 2
name: cross-cutting-consumer-inspect-repository-dependency-m-7ad8
description: "Adoption of ruff_db as the Incremental Query and File Storage Foundation for IDE Services: Consumer Inspect Repository Dependency Manifest Lock"
metadata:
  actual:
    adr_id: 7ad823ae-8ae2-4d3f-af54-7da41399c5ea
    status: accepted
    candidate_group_id: e48b125d-bc0f-46a4-8af5-6adc02158965
    evidence:
      source: deep
  scope:
    root: crates/ty_ide
    paths:
      - src/**
---

# Adoption of ruff_db as the Incremental Query and File Storage Foundation for IDE Services: Consumer Inspect Repository Dependency Manifest Lock

Scope: applies to `crates/ty_ide/src/**`.

These rules are ALWAYS ACTIVE for:
- All IDE service modules providing language capabilities including folding ranges, signature help, selection ranges, type hierarchies, semantic tokens, and inline hints.
- Any submodule performing syntax inspection, source text retrieval, or file-level diagnostic generation.

### Rules

- **R-7AD823AE-001** MUST: The consumer MUST inspect the repository dependency manifest and lock artifact to resolve the exact locked version of ruff_db prior to introducing or updating database query integrations.

### Verify

- Discover and execute the repository test suite to validate that IDE query implementations compile and pass all functional assertions.
- Run the repository structural checks to verify that no direct filesystem reads or independent AST parsers exist within IDE feature modules.

**Accept when:**

- All unit tests validating IDE language capabilities pass against the database query implementation.
- Static analysis checks verify that source representations and syntax trees are queried through ruff_db abstractions.

<enforcement>
Claude Code MUST NOT skip or defer verification.
- Verified by: Continuous integration test suites running end-to-end IDE feature validations.
- Verified by: Static architectural lint rules preventing raw filesystem access within IDE query modules.
- Violation handling: Pull requests introducing unmemoized file parsing or bypassing ruff_db interfaces are blocked at review.
- Violation handling: Code introducing direct file input/output in IDE crates must be refactored to consume the database handle.
- Exception process: Architectural exceptions permitting unmemoized parsing require review and sign-off by the language infrastructure maintainers.
- Exception process: Documented performance evaluations must demonstrate why database memoization is infeasible for the excepted path.
</enforcement>
