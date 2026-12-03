---
version: 2
name: cross-cutting-serialize-data-model-serialization-befor-f16c
description: "Adoption of serde::Serialize for Data Model Serialization: Before Implementing Consuming Serialization Dependencies Consumer"
metadata:
  actual:
    adr_id: f16cba17-0d75-43cd-9023-a4ba37d404d2
    status: accepted
    candidate_group_id: 1ee36de9-76d1-46f6-a795-d9f58a9ade47
    evidence:
      source: deep
  scope:
    root: crates/ruff_ranged_value
    paths:
      - src/**
---

# Adoption of serde::Serialize for Data Model Serialization: Before Implementing Consuming Serialization Dependencies Consumer

Scope: applies to `crates/ruff_ranged_value/src/**`.

These rules are ALWAYS ACTIVE for:
- Domain structures representing configuration and positioned source data that require serialization.

### Rules

- **R-F16CBA17-001** MUST: Before implementing or consuming serialization dependencies, the consumer MUST inspect the repository lock artifact to determine the exact resolved dependency version and verify API compatibility against official documentation for that exact version.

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
