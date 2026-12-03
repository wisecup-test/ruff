---
version: 2
name: cross-cutting-flag-types-defined-via-bitflags-891d
description: "bitflags for Format Conversion Flags: Flag Types Defined Via Bitflags Expose"
metadata:
  actual:
    adr_id: 891d9641-8fce-4a6a-9f92-bbe61b40009b
    status: accepted
    candidate_group_id: 708ee25c-c293-42b5-84eb-53152bd53f08
    evidence:
      source: deep
  scope:
    root: crates/ruff_python_literal
    paths:
      - src/**
---

# bitflags for Format Conversion Flags: Flag Types Defined Via Bitflags Expose

Scope: applies to `crates/ruff_python_literal/src/**`.

These rules are ALWAYS ACTIVE for:
- Formatting specification parsers and literal parsing components requiring bitmask flag representations.

### Rules

- **R-891D9641-001** MUST: Flag types defined via bitflags MUST expose standardized empty and composite flag initializers for format specification parsing and validation routines.

### Verify

- Discover and run the project test suite targeting format specifier parsing to validate bitflag operations.
- Execute the repository static analysis and code verification checks to ensure compliance with flag type conventions.

**Accept when:**

- All unit tests validating format specifier flag combinations pass without errors.
- Static verification checks report no type mismatches or unhandled flag bits.

<enforcement>
Claude Code MUST NOT skip or defer verification.
- Verified by: Automated continuous integration test suites verifying format parsing.
- Verified by: Peer review of pull requests touching format specification data structures.
- Violation handling: Reject pull requests defining compound flags using raw primitive integers or unencapsulated boolean fields.
- Violation handling: Require remediation to adopt bitflags macro definitions prior to merge.
- Exception process: Submit an architectural request demonstrating why bitflags is unsuitable for a specific low-level data representation.
- Exception process: Obtain approval from module maintainers before using alternative flag representations.
</enforcement>
