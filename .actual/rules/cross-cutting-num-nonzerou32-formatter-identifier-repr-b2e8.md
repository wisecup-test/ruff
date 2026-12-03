---
version: 2
name: cross-cutting-num-nonzerou32-formatter-identifier-repr-b2e8
description: "Adoption of std::num::NonZeroU32 for Formatter Identifier Representation: Identifier Construction Validate Non Zero Preconditions"
metadata:
  actual:
    adr_id: b2e87877-421a-4f90-94e9-0144275ab85f
    status: accepted
    candidate_group_id: 7fae10cf-c7e3-4ce6-bdab-cab45dac79fe
    evidence:
      source: deep
  scope:
    root: crates/ruff_formatter
    paths:
      - src/**
---

# Adoption of std::num::NonZeroU32 for Formatter Identifier Representation: Identifier Construction Validate Non Zero Preconditions

Scope: applies to `crates/ruff_formatter/src/**`.

These rules are ALWAYS ACTIVE for:
- Internal identifier types, format element tags, and group IDs within formatting engine data structures.
- Data structures requiring compact optional representation where zero is not a valid semantic state.

### Rules

- **R-B2E87877-001** MUST: Identifier construction MUST validate non-zero preconditions at boundary entry points using checked conversions that return None or typed errors on zero input.

### Verify

- Discover and execute the project's static analysis test suite to verify that identifier types conform to non-zero requirements.
- Discover and run the project's layout and memory assertion test cases to confirm niche optimization in optional identifier structs.

**Accept when:**

- All internal format group and element identifier structs wrap std::num::NonZeroU32 and pass compile-time type verification.
- Test suites validating memory layouts confirm that Option-wrapped identifier types occupy the same memory footprint as raw primitive integers.
- No raw integer primitives are used with manual zero sentinels for group or element identifiers.

<enforcement>
Claude Code MUST NOT skip or defer verification.
- Verified by: Continuous integration test passes and static analysis linter rules.
- Verified by: Peer code review verification during pull request reviews.
- Violation handling: Pull requests introducing raw primitive integers for identifier states will be blocked until refactored to use std::num::NonZeroU32.
- Violation handling: Automated linter failures on manual zero-sentinel checks in formatting data structures.
- Exception process: Submit an architectural review request detailing the technical constraint requiring raw integer primitives along with profiling evidence.
</enforcement>
