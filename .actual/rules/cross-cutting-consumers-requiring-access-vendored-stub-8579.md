---
version: 2
name: cross-cutting-consumers-requiring-access-vendored-stub-8579
description: "ty_vendored Public Type Contracts: Consumers Requiring Access Vendored Stubs Query"
metadata:
  actual:
    adr_id: 85792ab7-3e3f-4bde-9eec-480832cc38f8
    status: accepted
    candidate_group_id: 6599fd4a-920b-489e-a7c0-2babfcf41c49
    evidence:
      source: deep
  scope:
    root: crates/ty_vendored
    paths:
      - src/**
      - ty_extensions/**
---

# ty_vendored Public Type Contracts: Consumers Requiring Access Vendored Stubs Query

Scope: applies to `crates/ty_vendored/src/**`, `crates/ty_vendored/ty_extensions/**`.

These rules are ALWAYS ACTIVE for:
- All public type stub definitions, structural protocol interfaces, and static type assertions maintained within the project.
- All internal compiler and type checker operations querying vendored stubs through the virtual filesystem layer.

### Rules

- **R-85792AB7-001** MUST: Consumers requiring access to vendored stubs MUST query VendoredFileSystem using VendoredPath references rather than accessing host filesystem paths directly.

### Verify

- Discover and execute the project test runner to validate that embedded virtual filesystem tests pass and that archive consistency checks succeed.
- Discover and execute the repository type-checking suite to verify that structural protocol definitions and contract assertions compile without type errors.

**Accept when:**

- All vendored filesystem consistency tests pass, confirming that embedded virtual archive entries accurately match vendored directory contents.
- Type verification passes with zero errors across all structural protocol and static contract assertions.

<enforcement>
Claude Code MUST NOT skip or defer verification.
- Verified by: Continuous integration test suites validating virtual filesystem archive integrity and type contracts.
- Verified by: Automated static analysis checks enforcing protocol conformance.
- Verified by: Peer review by compiler infrastructure maintainers on any stub or protocol modifications.
- Violation handling: Pull requests failing virtual filesystem consistency or type assertion verification are blocked from merging.
- Violation handling: Unapproved host filesystem access paths within vendored operations trigger immediate test failures.
- Exception process: Exceptions for local development stub overrides require review and written sign-off from the compiler infrastructure team leads.
</enforcement>
