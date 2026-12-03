---
version: 2
name: cross-cutting-developers-consult-repository-dependency-2575
description: "Adoption of unicode_width for String Display Width Calculations: Developers Consult Repository Dependency Manifest Inspect"
metadata:
  actual:
    adr_id: 257589b4-3014-42f2-bfbe-5624d5257ecb
    status: accepted
    candidate_group_id: 9384d80e-7f8e-43d2-a716-8a0640cb6936
    evidence:
      source: deep
  scope:
    root: crates/ruff_annotate_snippets
    paths:
      - src/**
---

# Adoption of unicode_width for String Display Width Calculations: Developers Consult Repository Dependency Manifest Inspect

Scope: applies to `crates/ruff_annotate_snippets/src/**`.

These rules are ALWAYS ACTIVE for:
- Formatting and rendering components responsible for aligning diagnostic snippets and terminal output.

### Rules

- **R-257589B4-001** MUST: Developers MUST consult the repository dependency manifest and inspect the authoritative lock artifact to verify the exact resolved version of unicode_width before invoking its APIs.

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
