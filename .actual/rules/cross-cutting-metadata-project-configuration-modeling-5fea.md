---
version: 2
name: cross-cutting-metadata-project-configuration-modeling-5fea
description: "Adoption of ty_project::metadata for Project Configuration Modeling: Modules Performing Path Normalization Version Resolution"
metadata:
  actual:
    adr_id: 5feaa030-b5a0-4e60-949c-6b825ccb973a
    status: accepted
    candidate_group_id: 27b46b3b-a5e0-4214-b5d5-ae6a6267a4df
    evidence:
      source: deep
  scope:
    root: crates/ruff_benchmark
    paths:
      - benches/**
---

# Adoption of ty_project::metadata for Project Configuration Modeling: Modules Performing Path Normalization Version Resolution

Scope: applies to `crates/ruff_benchmark/benches/**`.

These rules are ALWAYS ACTIVE for:
- All workspace components, benchmarks, and resolution engines handling project configuration, target language versions, or workspace-relative filesystem paths.

### Rules

- **R-5FEAA030-001** SHOULD: Modules performing path normalization or version resolution SHOULD rely on methods exposed by ty_project::metadata rather than external utility functions.

### Verify

- Discover and execute the repository compilation checks across all benchmark and library targets to verify domain type compliance.
- Discover and run repository static analysis suites to confirm no unvalidated path or target version primitives bypass the domain model.

**Accept when:**

- All metadata-consuming benchmarks and resolution modules compile against ty_project::metadata types without type conversion errors.
- Static analysis and verification suites pass without detecting ad-hoc path or target version representations in evaluation harnesses.

<enforcement>
Claude Code MUST NOT skip or defer verification.
- Verified by: Automated static verification and compiler checks in the continuous integration pipeline.
- Verified by: Peer architectural code review enforcing domain model usage across workspace crates.
- Violation handling: Build failures triggered by type mismatches when raw primitive types are supplied.
- Violation handling: Rejection of pull requests introducing localized or unvalidated path and target version structures.
- Exception process: Submit an architectural waiver detailing why domain metadata types cannot be utilized.
- Exception process: Obtain approval from module maintainers and document the conversion boundary explicitly.
</enforcement>
