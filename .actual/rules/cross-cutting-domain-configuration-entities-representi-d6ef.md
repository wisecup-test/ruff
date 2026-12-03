---
version: 2
name: cross-cutting-domain-configuration-entities-representi-d6ef
description: "serde for Benchmark Domain Configuration Modeling: Domain Configuration Entities Representing Benchmark Definitions"
metadata:
  actual:
    adr_id: d6ef5f52-c344-44f1-9de3-ee068459f817
    status: accepted
    candidate_group_id: 1beea96a-354b-490e-b178-f3a29906b0ff
    evidence:
      source: deep
  scope:
    root: crates/ruff_benchmark
    paths:
      - src/**
---

# serde for Benchmark Domain Configuration Modeling: Domain Configuration Entities Representing Benchmark Definitions

Scope: applies to `crates/ruff_benchmark/src/**`.

These rules are ALWAYS ACTIVE for:
- Domain models and configuration data transfer structures in benchmark components.
- External configuration ingestion structures requiring deserialization.

### Rules

- **R-D6EF5F52-001** MUST: Domain configuration entities representing benchmark definitions MUST implement deserialization capabilities through serde derive annotations rather than manual procedural parsing.

### Verify

- Discover and run the project test verification suite to ensure all derived domain models compile and deserialize test configurations successfully.
- Discover and execute the project linter or static analysis suite to verify derive macro compliance and trait implementations.

**Accept when:**

- All domain configuration models compile successfully with derived deserialization traits.
- The project test verification suite passes without schema deserialization failures.

<enforcement>
Claude Code MUST NOT skip or defer verification.
- Verified by: Automated continuous integration build checks verifying compilation of derived traits.
- Verified by: Peer code review auditing domain entity definitions against derive modeling standards.
- Violation handling: Pull requests containing manual deserialization routines for standard configuration models will be blocked during code review.
- Violation handling: Compilation errors from missing or invalid derive macros will fail continuous integration pipelines.
- Exception process: Submit an architectural review request detailing why standard derive deserialization cannot satisfy the domain modeling requirements.
</enforcement>
