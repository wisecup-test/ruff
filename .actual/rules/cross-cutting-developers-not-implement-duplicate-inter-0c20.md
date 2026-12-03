---
version: 2
name: cross-cutting-developers-not-implement-duplicate-inter-0c20
description: "Adopt itertools for Iterator Combinators and Sequence Transformation: Developers Not Implement Duplicate Internal Collection"
metadata:
  actual:
    adr_id: 0c20fe4f-0f6b-4374-baf8-4177ceca11c6
    status: accepted
    candidate_group_id: 1cfc3af6-b75c-41e3-b852-983acfc0ab96
    evidence:
      source: deep
  scope:
    root: crates/ruff_dev
    paths:
      - src/**
---

# Adopt itertools for Iterator Combinators and Sequence Transformation: Developers Not Implement Duplicate Internal Collection

Scope: applies to `crates/ruff_dev/src/**`.

These rules are ALWAYS ACTIVE for:
- Modules performing sequence transformation, code generation, rule aggregation, or formatted text synthesis
- Components processing iterator streams that require combinators absent from the standard iterator interface

### Rules

- **R-0C20FE4F-001** MUST_NOT: Developers MUST_NOT implement duplicate internal collection utilities when equivalent functional combinators exist within the adopted itertools::Itertools trait.

### Verify

- Discover the workspace build and test execution command from repository manifests and run the test suite to verify code generation passes.
- Discover and run the project code linter and formatting checks to confirm adherence to iterator usage conventions.

**Accept when:**

- The project test suite passes with all generator outputs verified as up to date.
- No compilation errors or unresolved symbol warnings occur when invoking itertools::Itertools combinators.

<enforcement>
Claude Code MUST NOT skip or defer verification.
- Verified by: Continuous integration test suite executions verifying generator outputs match expected artifacts.
- Verified by: Peer code reviews auditing iterator pipeline readability and proper trait scoping.
- Violation handling: Pull requests introducing redundant custom iterator helpers or failing generator checks are blocked from merging.
- Violation handling: Non-compliant iteration patterns must be refactored to standard itertools combinators prior to approval.
- Exception process: Propose an architectural amendment to the engineering team detailing why built-in or custom iteration is strictly required over the shared library.
</enforcement>
