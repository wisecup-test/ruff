---
version: 2
name: cross-cutting-consumers-inspect-repository-dependency-d990
description: "Adopt itertools for Iterator Combinators and Sequence Transformation: Consumers Inspect Repository Dependency Manifest Resolution"
metadata:
  actual:
    adr_id: d9902fa8-c396-4c82-bc1e-6b60ad524c1b
    status: accepted
    candidate_group_id: 1cfc3af6-b75c-41e3-b852-983acfc0ab96
    evidence:
      source: deep
  scope:
    root: crates/ruff_dev
    paths:
      - src/**
---

# Adopt itertools for Iterator Combinators and Sequence Transformation: Consumers Inspect Repository Dependency Manifest Resolution

Scope: applies to `crates/ruff_dev/src/**`.

These rules are ALWAYS ACTIVE for:
- Modules performing sequence transformation, code generation, rule aggregation, or formatted text synthesis
- Components processing iterator streams that require combinators absent from the standard iterator interface

### Rules

- **R-D9902FA8-001** MUST: Consumers MUST inspect the repository dependency manifest and resolution lock artifact to verify the exact resolved version of itertools before implementing or invoking its combinator interfaces.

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
