---
version: 2
name: cross-cutting-codebase-use-unicode-width-its-3cdf
description: "Adoption of unicode_width for String Display Width Calculations: Codebase Use Unicode Width Its Unicodewidthstr"
metadata:
  actual:
    adr_id: 3cdf3344-d2be-4dca-b385-e2acb8bc210f
    status: accepted
    candidate_group_id: 9384d80e-7f8e-43d2-a716-8a0640cb6936
    evidence:
      source: deep
  scope:
    root: crates/ruff_annotate_snippets
    paths:
      - src/**
---

# Adoption of unicode_width for String Display Width Calculations: Codebase Use Unicode Width Its Unicodewidthstr

Scope: applies to `crates/ruff_annotate_snippets/src/**`.

These rules are ALWAYS ACTIVE for:
- Formatting and rendering components responsible for aligning diagnostic snippets and terminal output.

### Rules

- **R-3CDF3344-001** MUST: The codebase MUST use unicode_width and its UnicodeWidthStr trait for calculating visible column widths of strings during snippet formatting and terminal display rendering.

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
