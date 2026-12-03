---
version: 2
name: cross-cutting-generated-flag-types-derive-standard-0aae
description: "bitflags Adoption for Parser State Management: Generated Flag Types Derive Standard Traits"
metadata:
  actual:
    adr_id: 0aaef97a-0c09-45b5-b13e-8efeadb7cb1a
    status: accepted
    candidate_group_id: 0842944f-75b9-438a-935b-b6704a29d2dd
    evidence:
      source: deep
  scope:
    root: crates/ruff_python_parser
    paths:
      - src/parser/**
---

# bitflags Adoption for Parser State Management: Generated Flag Types Derive Standard Traits

Scope: applies to `crates/ruff_python_parser/src/parser/**`.

These rules are ALWAYS ACTIVE for:
- Contextual state flags and parsing options within syntax parsing modules
- Combinable bitmask definitions across token processing and expression analysis

### Rules

- **R-0AAEF97A-001** MUST: Generated flag types MUST derive standard traits for equality and debugging to maintain consistency across parser modules.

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
