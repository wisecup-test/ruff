---
version: 2
name: cross-cutting-internal-modules-define-type-aliases-7234
description: "Adoption of rustc_hash for High-Performance Map Operations in Formatter Modules: Internal Modules Define Type Aliases Specialized"
metadata:
  actual:
    adr_id: 723407c0-6cbf-4e6d-b7a6-cf2a3014e9e3
    status: accepted
    candidate_group_id: e1fefeca-a982-4392-9616-f3178bfccc27
    evidence:
      source: deep
  scope:
    root: crates/ruff_formatter
    paths:
      - src/**
---

# Adoption of rustc_hash for High-Performance Map Operations in Formatter Modules: Internal Modules Define Type Aliases Specialized

Scope: applies to `crates/ruff_formatter/src/**`.

These rules are ALWAYS ACTIVE for:
- Internal formatting engine modules managing syntax trees, format elements, layout buffers, and document serialization.

### Rules

- **R-723407C0-001** MAY: Internal modules MAY define type aliases for specialized map instantiations to maintain uniform key-value semantics across formatting passes.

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
