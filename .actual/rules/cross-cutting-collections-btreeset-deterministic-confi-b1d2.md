---
version: 2
name: cross-cutting-collections-btreeset-deterministic-confi-b1d2
description: "Adoption of std::collections::BTreeSet for Deterministic Configuration and State Collections: System Use Std Collections Btreeset Collection"
metadata:
  actual:
    adr_id: b1d2cf52-c27a-4020-ae24-0767ab352d03
    status: accepted
    candidate_group_id: 4a80f43a-4e01-4012-a57b-649907800098
    evidence:
      source: deep
  scope:
    root: crates/ruff_linter
    paths:
      - src/fix/**
      - src/rules/**
---

# Adoption of std::collections::BTreeSet for Deterministic Configuration and State Collections: System Use Std Collections Btreeset Collection

Scope: applies to `crates/ruff_linter/src/fix/**`, `crates/ruff_linter/src/rules/**`.

These rules are ALWAYS ACTIVE for:
- Configuration setting models that derive caching, serialization, and equality contracts.
- Rule option declarations and import requirement definitions within linter submodules.
- Diagnostic collection structures and fix generation pipelines requiring deterministic ordering.

### Rules

- **R-B1D2CF52-001** MUST: The system MUST use std::collections::BTreeSet for all collection fields in configuration structs, rule setting definitions, and public options that contribute to cache keys or serialized states.

### Verify

- Discover the workspace verification runner from repository metadata and execute the test suite across all rule packages.
- Discover and run static analysis checks defined in the repository to ensure all configuration models adhere to trait requirements.

**Accept when:**

- All configuration and rule setting unit tests pass with zero non-deterministic snapshot variances.
- All collection fields in configuration structs implement deterministic ordering and pass cache key consistency validations.

<enforcement>
Claude Code MUST NOT skip or defer verification.
- Verified by: Automated continuous integration test suites verifying snapshot stability and deterministic fix generation.
- Verified by: Peer code review auditing all new configuration structs and rule settings for proper collection type usage.
- Violation handling: Pull requests introducing non-deterministic collections into configuration or cache-affecting structures must be blocked until converted to ordered sets.
- Violation handling: Static test failures caused by order-dependent diffs will trigger immediate build rejection.
- Exception process: Submit an architectural review request detailing performance benchmarks and proving that the collection has no impact on caching, serialization, or user-visible ordering.
</enforcement>
