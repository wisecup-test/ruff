---
version: 2
name: cross-cutting-data-structures-representing-domain-mode-a61a
description: "Adopt Serde Derive Macros for Domain Model Serialization and Deserialization: Data Structures Representing Domain Models That"
metadata:
  actual:
    adr_id: a61ac9ee-2678-43c2-a01d-1245778f4cad
    status: accepted
    candidate_group_id: 4e7f06db-5ac7-4e24-992d-1a7984f2910f
    evidence:
      source: deep
  scope:
    root: crates/ruff_linter
    paths:
      - src/**
---

# Adopt Serde Derive Macros for Domain Model Serialization and Deserialization: Data Structures Representing Domain Models That

Scope: applies to `crates/ruff_linter/src/**`.

These rules are ALWAYS ACTIVE for:
- Domain entities, configuration settings, rule selectors, and structured output payloads that are transferred across process boundaries or persisted to storage.

### Rules

- **R-A61AC9EE-001** SHOULD: Data structures representing domain models that require debugging, cloning, or equality comparison SHOULD derive Debug, Clone, and PartialEq alongside serialization traits to maintain standard value ergonomics.

### Verify

- Discover and run the project test suite using the project build system to verify that all serialized data models pass unit and snapshot validations.
- Discover and execute the compiler check command defined in the project build configuration to ensure procedural derive macros expand without errors.

**Accept when:**

- All domain structures requiring serialization successfully compile with derived trait implementations.
- Test suites validating serialization output and snapshot consistency execute with zero failures.

<enforcement>
Claude Code MUST NOT skip or defer verification.
- Verified by: Automated continuous integration testing pipelines that execute build checks and test suites on all pull requests.
- Verified by: Peer code review ensuring declarative derive attributes are consistently applied to data models.
- Violation handling: Continuous integration builds fail when manual trait implementations or malformed serialization derives are introduced.
- Violation handling: Pull requests violating serialization standards are blocked until converted to declarative macro patterns.
- Exception process: Teams submit an exception request detailing why custom serialization is strictly required, requiring architecture lead approval.
</enforcement>
