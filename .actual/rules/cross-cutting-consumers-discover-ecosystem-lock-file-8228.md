---
version: 2
name: cross-cutting-consumers-discover-ecosystem-lock-file-8228
description: "Adoption of strum IntoEnumIterator for Enumeration Variant Iteration: Consumers Discover Ecosystem Lock File Verify"
metadata:
  actual:
    adr_id: 822845da-9ab3-4453-9361-e70512578e72
    status: accepted
    candidate_group_id: 67273a92-78c1-4e99-bf57-34afc21d0c74
    evidence:
      source: deep
  scope:
    root: crates/ruff_workspace
    paths:
      - src/**
---

# Adoption of strum IntoEnumIterator for Enumeration Variant Iteration: Consumers Discover Ecosystem Lock File Verify

Scope: applies to `crates/ruff_workspace/src/**`.

These rules are ALWAYS ACTIVE for:
- Domain and configuration enumeration types requiring traversal across their variant sets.
- Workspace configuration options, rule selectors, and settings normalization modules.

### Rules

- **R-822845DA-001** MUST: Consumers MUST discover the ecosystem lock file and verify the resolved dependency version before consuming the IntoEnumIterator trait.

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
