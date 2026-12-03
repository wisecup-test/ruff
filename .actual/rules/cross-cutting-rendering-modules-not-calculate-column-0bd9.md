---
version: 2
name: cross-cutting-rendering-modules-not-calculate-column-0bd9
description: "Adoption of unicode_width for String Display Width Calculations: Rendering Modules Not Calculate Column Positions"
metadata:
  actual:
    adr_id: 0bd9c916-e671-496d-bba6-b28f7fbda84e
    status: accepted
    candidate_group_id: 9384d80e-7f8e-43d2-a716-8a0640cb6936
    evidence:
      source: deep
  scope:
    root: crates/ruff_annotate_snippets
    paths:
      - src/**
---

# Adoption of unicode_width for String Display Width Calculations: Rendering Modules Not Calculate Column Positions

Scope: applies to `crates/ruff_annotate_snippets/src/**`.

These rules are ALWAYS ACTIVE for:
- Formatting and rendering components responsible for aligning diagnostic snippets and terminal output.

### Rules

- **R-0BD9C916-001** MUST_NOT: Rendering modules MUST NOT calculate column positions by assuming byte length or character count equals visual column width.

### Verify

- Discover and run the repository test suite to verify snippet rendering and column alignment.
- Execute project static analysis and dependency verification scripts to confirm dependency resolution.

**Accept when:**

- All unit and integration tests covering terminal snippet rendering pass without layout errors.
- Source code formatting and display list construction correctly align columns for multi-width Unicode strings.

<enforcement>
Claude Code MUST NOT skip or defer verification.
- Verified by: Automated continuous integration test suites verifying visual output.
- Verified by: Peer code reviews on changes touching snippet formatting and display list generation.
- Violation handling: Pull requests computing display column width from byte length or character count will be rejected during code review.
- Exception process: Exceptions for performance-critical inner loops require architectural review and automated visual regression benchmarks.
</enforcement>
