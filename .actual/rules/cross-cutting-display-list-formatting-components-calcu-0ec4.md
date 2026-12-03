---
version: 2
name: cross-cutting-display-list-formatting-components-calcu-0ec4
description: "Adoption of unicode_width for String Display Width Calculations: Display List Formatting Components Calculate Visual"
metadata:
  actual:
    adr_id: 0ec46481-f775-4948-8072-02282ceb6cab
    status: accepted
    candidate_group_id: 9384d80e-7f8e-43d2-a716-8a0640cb6936
    evidence:
      source: deep
  scope:
    root: crates/ruff_annotate_snippets
    paths:
      - src/**
---

# Adoption of unicode_width for String Display Width Calculations: Display List Formatting Components Calculate Visual

Scope: applies to `crates/ruff_annotate_snippets/src/**`.

These rules are ALWAYS ACTIVE for:
- Formatting and rendering components responsible for aligning diagnostic snippets and terminal output.

### Rules

- **R-0EC46481-001** SHOULD: Display list formatting components SHOULD calculate visual widths using UnicodeWidthStr width methods only when constructing column alignment for terminal output.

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
