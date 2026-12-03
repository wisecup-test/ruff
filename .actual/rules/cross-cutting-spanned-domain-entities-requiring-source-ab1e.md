---
version: 2
name: cross-cutting-spanned-domain-entities-requiring-source-ab1e
description: "Domain Value Range Tracking with toml::Spanned: Domain Entities Requiring Source Location Attribution"
metadata:
  actual:
    adr_id: ab1e8d8a-2236-488d-96ee-768cf9573cc9
    status: accepted
    candidate_group_id: 118579ec-5cb2-4480-b40a-2f7f3277b704
    evidence:
      source: deep
  scope:
    root: crates/ruff_ranged_value
    paths:
      - src/**
---

# Domain Value Range Tracking with toml::Spanned: Domain Entities Requiring Source Location Attribution

Scope: applies to `crates/ruff_ranged_value/src/**`.

These rules are ALWAYS ACTIVE for:
- Domain value representations and configuration data structures requiring source span provenance.
- Domain entities exposed through public APIs requiring serialization support.

### Rules

- **R-AB1E8D8A-001** MUST: Domain entities requiring source location attribution MUST encapsulate configuration values within toml::Spanned wrappers to preserve byte offsets alongside the underlying payload.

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
