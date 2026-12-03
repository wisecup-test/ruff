---
version: 2
name: cross-cutting-data-structures-custom-representation-re-1940
description: "Adopt Serde Derive Macros for Domain Model Serialization and Deserialization: Data Structures Custom Representation Requirements Utilize"
metadata:
  actual:
    adr_id: 1940d009-b115-4b23-af66-b1ea73c5aa94
    status: accepted
    candidate_group_id: 4e7f06db-5ac7-4e24-992d-1a7984f2910f
    evidence:
      source: deep
  scope:
    root: crates/ruff_linter
    paths:
      - src/**
---

# Adopt Serde Derive Macros for Domain Model Serialization and Deserialization: Data Structures Custom Representation Requirements Utilize

Scope: applies to `crates/ruff_linter/src/**`.

These rules are ALWAYS ACTIVE for:
- Domain entities, configuration settings, rule selectors, and structured output payloads that are transferred across process boundaries or persisted to storage.

### Rules

- **R-1940D009-001** MAY: Data structures with custom representation requirements MAY utilize field and container attributes provided by the serialization framework to customize representation names or omit unneeded values.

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
