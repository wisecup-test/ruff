---
version: 2
name: cross-cutting-enumerations-that-carry-runtime-payload-867a
description: "Adoption of strum IntoEnumIterator for Enumeration Variant Iteration: Enumerations That Carry Runtime Payload Data"
metadata:
  actual:
    adr_id: 867ac019-d245-4147-b2e4-372d1c028ff8
    status: accepted
    candidate_group_id: 67273a92-78c1-4e99-bf57-34afc21d0c74
    evidence:
      source: deep
  scope:
    root: crates/ruff_workspace
    paths:
      - src/**
---

# Adoption of strum IntoEnumIterator for Enumeration Variant Iteration: Enumerations That Carry Runtime Payload Data

Scope: applies to `crates/ruff_workspace/src/**`.

These rules are ALWAYS ACTIVE for:
- Domain and configuration enumeration types requiring traversal across their variant sets.
- Workspace configuration options, rule selectors, and settings normalization modules.

### Rules

- **R-867AC019-001** MAY: Enumerations that carry runtime payload data on variants MAY omit IntoEnumIterator where exhaustive static iteration over unit variants is not semantically appropriate.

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
