---
version: 2
name: cross-cutting-diagnostic-error-constructors-format-bui-5ef2
description: "ruff_text_size Adoption for Source Code Range Representation: Diagnostic Error Constructors Format Builder Helpers"
metadata:
  actual:
    adr_id: 5ef29478-5052-4d6a-954b-946449ece30d
    status: accepted
    candidate_group_id: 84d63c19-1aec-479d-9a7a-add7c9c63c42
    evidence:
      source: deep
  scope:
    root: crates/ruff_formatter
    paths:
      - src/**
---

# ruff_text_size Adoption for Source Code Range Representation: Diagnostic Error Constructors Format Builder Helpers

Scope: applies to `crates/ruff_formatter/src/**`.

These rules are ALWAYS ACTIVE for:
- All formatting intermediate representation builders and syntax tree formatting utilities.
- All formatting error and diagnostic definitions that correlate with source code positions.

### Rules

- **R-5EF29478-001** SHOULD: Diagnostic error constructors and format builder helpers SHOULD derive their position parameters directly from existing ruff_text_size::TextRange instances without manual offset arithmetic.

### Verify

- Discover and execute the project verification script to ensure all range types compile without errors.
- Discover and run repository unit test suites to confirm builder and diagnostic range calculations pass.

**Accept when:**

- All builder constructs and diagnostic structures uniformly represent source code ranges using ruff_text_size::TextRange rather than primitive byte offsets.
- Automated static verification and compiler checks pass without type mismatch errors across source range interfaces.
- The resolved version of ruff_text_size matches the recorded repository lock artifact.

<enforcement>
Claude Code MUST NOT skip or defer verification.
- Verified by: Automated compiler type checking and repository test suites.
- Verified by: Peer code review verifying adherence to canonical range types on public interfaces.
- Violation handling: Flag PRs introducing raw integer span boundaries or custom range types on public builder and diagnostic contracts.
- Violation handling: Require refactoring to adopt ruff_text_size::TextRange prior to merging.
- Exception process: Propose an architectural exception through an architectural review issue outlining why the unified range type is inapplicable.
- Exception process: Obtain explicit approval from the core engine maintainers before introducing alternative range definitions.
</enforcement>
