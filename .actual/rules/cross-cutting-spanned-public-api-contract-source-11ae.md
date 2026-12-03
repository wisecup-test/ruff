---
version: 2
name: cross-cutting-spanned-public-api-contract-source-11ae
description: "toml::Spanned Public API Contract for Source-Ranged Values: Wrapper Types Implementing Ranged Value Contracts"
metadata:
  actual:
    adr_id: 11ae9f7c-c193-457d-8982-7f19a1dfac43
    status: accepted
    candidate_group_id: bf90b058-fda8-499c-8d3b-4418bb9d54cb
    evidence:
      source: deep
  scope:
    root: crates/ruff_ranged_value
    paths:
      - src/**
---

# toml::Spanned Public API Contract for Source-Ranged Values: Wrapper Types Implementing Ranged Value Contracts

Scope: applies to `crates/ruff_ranged_value/src/**`.

These rules are ALWAYS ACTIVE for:
- Public data structures and configuration models that track source locations alongside parsed values
- Internal crates exposing syntax or configuration contracts requiring source provenance

### Rules

- **R-11AE9F7C-001** MUST: Wrapper types implementing ranged value contracts MUST expose new constructors and provide without_spans transformations to yield raw inner values stripped of parser location metadata.

### Verify

- Discover the workspace build and test execution script from repository metadata and execute the test suite for contract crates.
- Discover and run the workspace linter and static verification commands to ensure no raw parser span types leak across public API surfaces.

**Accept when:**

- All unit and integration tests exercising ranged value constructors, provenance flags, and span stripping pass without error.
- Public API verification confirms no unencapsulated parser span structures are exported in public crate interfaces.

<enforcement>
Claude Code MUST NOT skip or defer verification.
- Verified by: Continuous integration test suites and static analysis passes
- Verified by: Automated public API surface boundary checks during code review
- Violation handling: Build failure in continuous integration pipelines on API boundary check or type check failures
- Violation handling: Rejection of pull requests that expose raw parser span types or bypass provenance tracking constructors
- Exception process: Architectural review and written approval by workspace maintainers documenting why raw parser spans or custom provenance bypass is required
</enforcement>
