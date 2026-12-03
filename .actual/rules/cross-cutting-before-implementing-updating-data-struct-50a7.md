---
version: 2
name: cross-cutting-before-implementing-updating-data-struct-50a7
description: "Adopt Serde Derive Macros for Domain Model Serialization and Deserialization: Before Implementing Updating Data Structures Serialization"
metadata:
  actual:
    adr_id: 50a72e65-b039-4935-a2ba-3699f789469a
    status: accepted
    candidate_group_id: 4e7f06db-5ac7-4e24-992d-1a7984f2910f
    evidence:
      source: deep
  scope:
    root: crates/ruff_linter
    paths:
      - src/**
---

# Adopt Serde Derive Macros for Domain Model Serialization and Deserialization: Before Implementing Updating Data Structures Serialization

Scope: applies to `crates/ruff_linter/src/**`.

These rules are ALWAYS ACTIVE for:
- Domain entities, configuration settings, rule selectors, and structured output payloads that are transferred across process boundaries or persisted to storage.

### Rules

- **R-50A72E65-001** MUST: Before implementing or updating data structures using the serialization framework, the consumer MUST inspect the repository lock artifact to determine the exact resolved version and verify that all invoked derive macros and attributes conform to that release.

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
