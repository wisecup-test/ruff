---
version: 2
name: cross-cutting-trait-implementations-intoenumiterator-d-ac5e
description: "Adoption of strum IntoEnumIterator for Enumeration Variant Iteration: Trait Implementations Intoenumiterator Derived Declaratively Via"
metadata:
  actual:
    adr_id: ac5e0999-c350-45e1-8871-3cf6411c9e38
    status: accepted
    candidate_group_id: 67273a92-78c1-4e99-bf57-34afc21d0c74
    evidence:
      source: deep
  scope:
    root: crates/ruff_workspace
    paths:
      - src/**
---

# Adoption of strum IntoEnumIterator for Enumeration Variant Iteration: Trait Implementations Intoenumiterator Derived Declaratively Via

Scope: applies to `crates/ruff_workspace/src/**`.

These rules are ALWAYS ACTIVE for:
- Domain and configuration enumeration types requiring traversal across their variant sets.
- Workspace configuration options, rule selectors, and settings normalization modules.

### Rules

- **R-AC5E0999-001** SHOULD: Trait implementations for IntoEnumIterator SHOULD be derived declaratively via compile-time attribute macros rather than implemented through manual state-machine logic.

### Verify

- Discover the workspace test execution script and run all unit and integration tests covering configuration and option modeling modules.
- Discover the repository compilation command and verify that all modules deriving IntoEnumIterator compile cleanly without warnings or errors.

**Accept when:**

- All unit and integration test suites validating configuration parsing and option traversal pass without regressions.
- Static analysis and compilation succeed with all domain enumeration iterations derived via IntoEnumIterator.

<enforcement>
Claude Code MUST NOT skip or defer verification.
- Verified by: Automated test suite execution across configuration and option modeling modules.
- Verified by: Peer review checks ensuring no manual enumeration variant arrays are created.
- Violation handling: Pull requests introducing manual variant lists or omitting IntoEnumIterator on iterable enums must be blocked until remediated.
- Exception process: Submit an architectural exception request during code review detailing why declarative enum iteration cannot be used.
- Exception process: Obtain approval from module owners and provide explicit documentation on how variant synchronization is guaranteed.
</enforcement>
