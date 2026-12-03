---
version: 2
name: cross-cutting-domain-models-configuration-options-repo-392c
description: "Adopt Serde Derive Macros for Domain Model Serialization and Deserialization: Domain Models Configuration Options Reporting Structures"
metadata:
  actual:
    adr_id: 392cf727-899d-44fc-9a78-3ed761f85c90
    status: accepted
    candidate_group_id: 4e7f06db-5ac7-4e24-992d-1a7984f2910f
    evidence:
      source: deep
  scope:
    root: crates/ruff_linter
    paths:
      - src/**
---

# Adopt Serde Derive Macros for Domain Model Serialization and Deserialization: Domain Models Configuration Options Reporting Structures

Scope: applies to `crates/ruff_linter/src/**`.

These rules are ALWAYS ACTIVE for:
- Domain entities, configuration settings, rule selectors, and structured output payloads that are transferred across process boundaries or persisted to storage.

### Rules

- **R-392CF727-001** MUST: Domain models, configuration options, and reporting structures requiring serialization or deserialization MUST derive Serialize and Deserialize traits declaratively via procedural macros.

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
