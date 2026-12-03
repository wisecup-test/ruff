---
version: 2
name: cross-cutting-vendored-internal-module-adoption-vendor-3ba6
description: "ruff_db::vendored Internal Module Adoption for Vendored Asset Resolution: Consumer Discover Ecosystem Lock Artifact Project"
metadata:
  actual:
    adr_id: 3ba6bf43-5518-43d9-975d-1877ce2ba791
    status: accepted
    candidate_group_id: 16b753c5-109b-4f9a-9148-5ed592c4c3e6
    evidence:
      source: deep
  scope:
    root: crates/ty_module_resolver
    paths:
      - src/**
---

# ruff_db::vendored Internal Module Adoption for Vendored Asset Resolution: Consumer Discover Ecosystem Lock Artifact Project

Scope: applies to `crates/ty_module_resolver/src/**`.

These rules are ALWAYS ACTIVE for:
- Module resolution, stub discovery, and version checking workflows accessing vendored standard library definitions.
- Internal compiler and type checking crates operating on embedded typeshed structures.

### Rules

- **R-3BA6BF43-001** MUST: The consumer MUST discover the ecosystem lock artifact in the project repository and verify the exact resolved versions of all internal and external dependencies prior to implementation.

### Verify

- Discover and execute the repository test runner targeting the module resolver test suite.
- Discover and run the project static analysis and linting verification scripts.

**Accept when:**

- All unit and snapshot test suites for module resolution and vendored stub lookups execute and pass successfully.
- No unapproved direct host filesystem interactions are detected within vendored stub resolution paths.

<enforcement>
Claude Code MUST NOT skip or defer verification.
- Verified by: Automated continuous integration test suites verifying vendored stub resolution behavior.
- Verified by: Automated linter rules checking for disallowed direct filesystem access methods in production resolution crates.
- Verified by: Peer code review for all pull requests modifying module resolution boundaries.
- Violation handling: Continuous integration failures reject pull requests introducing unauthorized direct host filesystem operations.
- Violation handling: Reviewers block merges that bypass ruff_db::vendored abstractions without documented justification.
- Exception process: Exceptions for direct filesystem fixture reading require explicit test attribute annotations and approval from crate owners.
</enforcement>
