---
version: 2
name: cross-cutting-serialize-data-model-serialization-range-9bb4
description: "Adoption of serde::Serialize for Data Model Serialization: Ranged Source Mapped Data Models Encapsulate"
metadata:
  actual:
    adr_id: 9bb4deca-0f74-4ba1-a7de-eb799d81ab44
    status: accepted
    candidate_group_id: 1ee36de9-76d1-46f6-a795-d9f58a9ade47
    evidence:
      source: deep
  scope:
    root: crates/ruff_ranged_value
    paths:
      - src/**
---

# Adoption of serde::Serialize for Data Model Serialization: Ranged Source Mapped Data Models Encapsulate

Scope: applies to `crates/ruff_ranged_value/src/**`.

These rules are ALWAYS ACTIVE for:
- Domain structures representing configuration and positioned source data that require serialization.

### Rules

- **R-9BB4DECA-001** SHOULD: Ranged and source-mapped data models SHOULD encapsulate location metadata using toml::Spanned wrappers while providing public accessors to extract underlying values without metadata overhead.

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
