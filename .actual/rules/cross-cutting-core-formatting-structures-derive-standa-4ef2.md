---
version: 2
name: cross-cutting-core-formatting-structures-derive-standa-4ef2
description: "Adoption of rustc_hash for High-Performance Map Operations in Formatter Modules: Core Formatting Structures Derive Standard Traits"
metadata:
  actual:
    adr_id: 4ef25e79-a5cc-4053-971e-452b5f8c06ab
    status: accepted
    candidate_group_id: e1fefeca-a982-4392-9616-f3178bfccc27
    evidence:
      source: deep
  scope:
    root: crates/ruff_formatter
    paths:
      - src/**
---

# Adoption of rustc_hash for High-Performance Map Operations in Formatter Modules: Core Formatting Structures Derive Standard Traits

Scope: applies to `crates/ruff_formatter/src/**`.

These rules are ALWAYS ACTIVE for:
- Internal formatting engine modules managing syntax trees, format elements, layout buffers, and document serialization.

### Rules

- **R-4EF25E79-001** SHOULD: Core formatting structures SHOULD derive standard formatting traits to facilitate debugging and document inspection.

### Verify

- Discover and execute the project unit test suite to verify document display and formatting buffer consistency.
- Discover and run the project static analysis and linting verification scripts to ensure uniform collection usage across formatting modules.

**Accept when:**

- All unit tests exercising document formatting, tag validation, and buffer positions pass without regressions.
- Static verification scripts confirm zero unauthorized standard collection hashing usage in core formatting crates.

<enforcement>
Claude Code MUST NOT skip or defer verification.
- Verified by: Automated continuous integration test suites and static analysis linters.
- Verified by: Peer code review for all pull requests modifying formatter data structures and buffer operations.
- Violation handling: Pull requests introducing standard hashing maps in hot formatting paths will be blocked until converted to the approved fast map implementation.
- Exception process: Submit an architectural review request with accompanying performance profiling data and threat modeling justification to the module maintainers.
</enforcement>
