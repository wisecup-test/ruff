---
version: 2
name: cross-cutting-spanned-consumers-discover-project-depen-63c3
description: "Domain Value Range Tracking with toml::Spanned: Consumers Discover Project Dependency Lock Artifact"
metadata:
  actual:
    adr_id: 63c3ebd8-0b28-4605-a4c8-126dca8dae7c
    status: accepted
    candidate_group_id: 118579ec-5cb2-4480-b40a-2f7f3277b704
    evidence:
      source: deep
  scope:
    root: crates/ruff_ranged_value
    paths:
      - src/**
---

# Domain Value Range Tracking with toml::Spanned: Consumers Discover Project Dependency Lock Artifact

Scope: applies to `crates/ruff_ranged_value/src/**`.

These rules are ALWAYS ACTIVE for:
- Domain value representations and configuration data structures requiring source span provenance.
- Domain entities exposed through public APIs requiring serialization support.

### Rules

- **R-63C3EBD8-001** MUST: Consumers MUST discover the project dependency lock artifact and verify the exact resolved version of the serialization and configuration libraries before authoring domain models that depend on toml::Spanned.

### Verify

- Discover the workspace build tool from the project manifest and execute the test suite covering domain modeling and ranged value transformations.
- Discover the configured static analysis and linting tools from the repository configuration and verify that all ranged domain value types adhere to derive and public API contracts.

**Accept when:**

- All unit and integration tests verifying domain model instantiation, serialization, and span stripping pass without error.
- Static analysis and type verification confirm that ranged domain entities implement required derivation contracts and expose expected public API methods.

<enforcement>
Claude Code MUST NOT skip or defer verification.
- Verified by: Automated test suite execution in continuous integration verifying ranged value contracts.
- Verified by: Code review validation ensuring domain entities preserve spans using toml::Spanned wrappers.
- Violation handling: Pull requests omitting required span tracking or derive contracts on domain models will be blocked during code review.
- Violation handling: Static analysis and test failures will prevent automated merging of non-compliant domain structures.
- Exception process: Exceptions must be documented in an architectural exception ticket approved by project maintainers when domain models do not originate from parsed configurations.
</enforcement>
