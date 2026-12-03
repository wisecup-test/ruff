---
version: 2
name: cross-cutting-serialize-data-model-serialization-data-83ca
description: "Adoption of serde::Serialize for Data Model Serialization: Data Model Structures Deriving Serde Serialize"
metadata:
  actual:
    adr_id: 83ca77a0-e2b6-40a3-a56d-8a847f2561b7
    status: accepted
    candidate_group_id: 1ee36de9-76d1-46f6-a795-d9f58a9ade47
    evidence:
      source: deep
  scope:
    root: crates/ruff_ranged_value
    paths:
      - src/**
---

# Adoption of serde::Serialize for Data Model Serialization: Data Model Structures Deriving Serde Serialize

Scope: applies to `crates/ruff_ranged_value/src/**`.

These rules are ALWAYS ACTIVE for:
- Domain structures representing configuration and positioned source data that require serialization.

### Rules

- **R-83CA77A0-001** MUST_NOT: Data model structures deriving serde::Serialize MUST_NOT mutate internal state during serialization execution passes.

### Verify

- Discover the project manifest and execute standard static analysis and test validation suites defined by the project configuration.
- Discover and run the project compilation verification to confirm all derive macro expansions compile without warnings.

**Accept when:**

- All data models deriving serialization traits compile cleanly under project validation checks.
- Automated test suites verify that serialized data outputs conform to expected schema specifications.

<enforcement>
Claude Code MUST NOT skip or defer verification.
- Verified by: Continuous integration pipelines executing compilation and automated validation suites.
- Verified by: Code review verification ensuring consistent adoption of declarative derive attributes on serializable models.
- Violation handling: Code contributions containing manual serialization implementations without documented exceptions are rejected in review.
- Exception process: Exceptions require architectural review approval when wire protocols require custom formatting incompatible with standard derive macros.
</enforcement>
