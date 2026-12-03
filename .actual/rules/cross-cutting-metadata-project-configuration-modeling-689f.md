---
version: 2
name: cross-cutting-metadata-project-configuration-modeling-689f
description: "Adoption of ty_project::metadata for Project Configuration Modeling: Consumers Discover Repository Dependency Manifest Lock"
metadata:
  actual:
    adr_id: 689f2fbf-2fcd-419a-903d-6115ba192e41
    status: accepted
    candidate_group_id: 27b46b3b-a5e0-4214-b5d5-ae6a6267a4df
    evidence:
      source: deep
  scope:
    root: crates/ruff_benchmark
    paths:
      - benches/**
---

# Adoption of ty_project::metadata for Project Configuration Modeling: Consumers Discover Repository Dependency Manifest Lock

Scope: applies to `crates/ruff_benchmark/benches/**`.

These rules are ALWAYS ACTIVE for:
- All workspace components, benchmarks, and resolution engines handling project configuration, target language versions, or workspace-relative filesystem paths.

### Rules

- **R-689F2FBF-001** MUST: Consumers MUST discover the repository dependency manifest and lock artifact to resolve and verify the exact dependency configuration prior to implementation.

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
