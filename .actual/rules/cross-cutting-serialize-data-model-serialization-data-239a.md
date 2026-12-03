---
version: 2
name: cross-cutting-serialize-data-model-serialization-data-239a
description: "Adoption of serde::Serialize for Data Model Serialization: Data Model Structures Requiring Serialization Derive"
metadata:
  actual:
    adr_id: 239a29b7-e5c0-4f84-b2ec-3c7ab19cbb3a
    status: accepted
    candidate_group_id: 1ee36de9-76d1-46f6-a795-d9f58a9ade47
    evidence:
      source: deep
  scope:
    root: crates/ruff_ranged_value
    paths:
      - src/**
---

# Adoption of serde::Serialize for Data Model Serialization: Data Model Structures Requiring Serialization Derive

Scope: applies to `crates/ruff_ranged_value/src/**`.

These rules are ALWAYS ACTIVE for:
- Domain structures representing configuration and positioned source data that require serialization.

### Rules

- **R-239A29B7-001** MUST: Data model structures requiring serialization MUST derive serde::Serialize declaratively rather than implementing manual serialization visitor routines.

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
