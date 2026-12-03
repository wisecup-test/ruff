---
version: 2
name: cross-cutting-parser-interfaces-not-accept-multiple-fa31
description: "bitflags Adoption for Parser State Management: Parser Interfaces Not Accept Multiple Individual"
metadata:
  actual:
    adr_id: fa310644-6bc8-4567-8f46-6ea77c761285
    status: accepted
    candidate_group_id: 0842944f-75b9-438a-935b-b6704a29d2dd
    evidence:
      source: deep
  scope:
    root: crates/ruff_python_parser
    paths:
      - src/parser/**
---

# bitflags Adoption for Parser State Management: Parser Interfaces Not Accept Multiple Individual

Scope: applies to `crates/ruff_python_parser/src/parser/**`.

These rules are ALWAYS ACTIVE for:
- Contextual state flags and parsing options within syntax parsing modules
- Combinable bitmask definitions across token processing and expression analysis

### Rules

- **R-FA310644-001** SHOULD_NOT: Parser interfaces SHOULD NOT accept multiple individual boolean parameters when those flags represent combinable contextual options.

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
