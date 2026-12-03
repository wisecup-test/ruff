---
version: 2
name: cross-cutting-developers-verify-resolved-version-bitfl-01ea
description: "bitflags Adoption for Parser State Management: Developers Verify Resolved Version Bitflags Project"
metadata:
  actual:
    adr_id: 01ea75f7-10cc-4121-841c-a9eb1f0f1c38
    status: accepted
    candidate_group_id: 0842944f-75b9-438a-935b-b6704a29d2dd
    evidence:
      source: deep
  scope:
    root: crates/ruff_python_parser
    paths:
      - src/parser/**
---

# bitflags Adoption for Parser State Management: Developers Verify Resolved Version Bitflags Project

Scope: applies to `crates/ruff_python_parser/src/parser/**`.

These rules are ALWAYS ACTIVE for:
- Contextual state flags and parsing options within syntax parsing modules
- Combinable bitmask definitions across token processing and expression analysis

### Rules

- **R-01EA75F7-001** MUST: Developers MUST verify the resolved version of bitflags in the project lock artifact prior to adding or changing flag definitions.

### Verify

- Discover the repository build script from the project manifest and execute the primary test suite.
- Discover and run the project static analysis and linting verification tasks to ensure bitflags macro usage adheres to codebase conventions.

**Accept when:**

- All unit and integration test suites discovered via project configuration pass with zero errors.
- Type checking and static analysis verification workflows pass with no warnings or type errors regarding flag structures.

<enforcement>
Claude Code MUST NOT skip or defer verification.
- Verified by: Continuous integration test suite executions validating parser flag operations.
- Verified by: Peer code review checking adherence to bitflags macro usage instead of primitive bitmasks.
- Violation handling: Reject pull requests introducing raw bitmask integers or loose boolean parameter lists for combinable parser states.
- Violation handling: Require refactoring to bitflags::bitflags structures before code merge.
- Exception process: Submit an architectural review request detailing why bitflags cannot accommodate the specific memory layout or external interface requirement.
- Exception process: Document any approved exception directly alongside the exceptional type definition.
</enforcement>
