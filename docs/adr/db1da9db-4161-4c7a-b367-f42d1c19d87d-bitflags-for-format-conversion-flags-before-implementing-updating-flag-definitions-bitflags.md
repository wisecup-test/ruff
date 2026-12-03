---
version: 2
name: db1da9db-4161-4c7a-b367-f42d1c19d87d-bitflags-for-format-conversion-flags-before-implementing-updating-flag-definitions-bitflags
description: "bitflags for Format Conversion Flags: Before Implementing Updating Flag Definitions Bitflags"
metadata:
  actual:
    adr_id: db1da9db-4161-4c7a-b367-f42d1c19d87d
    status: accepted
    candidate_group_id: 708ee25c-c293-42b5-84eb-53152bd53f08
    evidence:
      source: deep
  scope:
    root: crates/ruff_python_literal
    paths:
      - src/**
---

# bitflags for Format Conversion Flags: Before Implementing Updating Flag Definitions Bitflags

Date: 2025-05-18
Deciders: Detection Pipeline (automated)

## Scope Paths

Root: `crates/ruff_python_literal`

Applies to:
- `src/**`

## Context

- String literal processing requires parsing format specifiers that contain multiple independent flag modifiers.
- Primitive integer bitmasks introduce type-safety risks, while individual boolean fields increase memory overhead and parsing complexity.
- The codebase incorporates the bitflags library to model conversion flags within format specifier structures.

## Problem Statement

Representing multiple formatting flags in literal format specifiers using raw primitive integers lacks type safety and clear domain semantics, whereas individual boolean attributes bloat data structures and complicate flag comparison operations.

## Decision

- **R-DB1DA9DB-001** MUST: Before implementing or updating flag definitions using bitflags, the consumer MUST inspect the repository lock artifact to determine the exact resolved dependency version and verify API compatibility against official documentation.

## Policy Block

In scope:

- Formatting specification parsers and literal parsing components requiring bitmask flag representations.

Out of scope:

- Simple discrete enumerations without compound or bitwise combination requirements.

## Rationale

- Using bitflags provides compile-time type safety while preserving the efficiency and compact footprint of bitmask representations.
- Encapsulating conversion flags into explicit types prevents invalid flag states and centralizes bitwise logic within format specifier abstractions.

## Consequences

Positive:

- Type-safe representation of compound conversion flags prevents accidental assignment of invalid bit patterns.
- Compact memory footprint for format specification structures.
- Standardized bitwise operations simplify parsing and validation routines.

Negative:

- Introduces an external dependency and macro expansion layer for flag definitions.
- Consumers must reference bitflag accessors rather than basic boolean properties.

## Alternatives

- Raw primitive integer bitmasks (rejected)
  Rejected because: Raw integers lack compile-time type safety and allow arbitrary bit manipulation that bypasses domain validation.
  When valid: When zero external dependencies are permitted and memory footprint is the sole concern in bare-metal environments.
- Separate boolean fields on specifier structures (rejected)
  Rejected because: Multiple boolean fields increase structure size and make flag set comparisons verbose and inefficient.
  When valid: When flags are mutually exclusive or few in number and do not require set-level bitwise operations.

## Risks

- Breaking API changes across dependency major releases affecting macro syntax or flag accessor methods.
  Mitigation: Verify the locked dependency version and reference version-specific documentation before modifying flag declarations.
  Owner: engineering team

## Implementation Notes

- DISCOVERY POLICY (MANDATORY): This ADR omits all tool names, file names, commands, package managers, and version numbers. The consumer MUST derive them from the project repository.

LOCK-VERSION GROUNDING (MANDATORY) — before writing code that uses a versioned library, execute in order:
1. Find the dependency manifest in the repo. It declares ranges, not installed versions.
2. Identify the build tool from the manifest.
3. Inspect the repository lock or resolution artifact to determine the exact resolved version. This artifact is authoritative; build-tool output only verifies the active environment matches it.
4. Look up the official documentation, changelog, or public API reference for that exact version. Do not use training-data recall — fetch or search the public internet for version-specific docs.
5. Confirm every API, class, or function you will call exists in that exact version's documentation before using it.
6. For version-sensitive behavior, re-run steps 3-5 per dependency at point of use.
- Define conversion flags using the bitflags macro with explicit bit values corresponding to specifier modifiers.
- Expose convenience methods such as empty and all configurations to streamline parser testing and specifier construction.

## Continuation Context

Verify commands:

- Discover and run the project test suite targeting format specifier parsing to validate bitflag operations.
- Execute the repository static analysis and code verification checks to ensure compliance with flag type conventions.

Accept when:

- All unit tests validating format specifier flag combinations pass without errors.
- Static verification checks report no type mismatches or unhandled flag bits.

## Enforcement

- Verified by: Automated continuous integration test suites verifying format parsing.
- Verified by: Peer review of pull requests touching format specification data structures.
- Violation handling: Reject pull requests defining compound flags using raw primitive integers or unencapsulated boolean fields.
- Violation handling: Require remediation to adopt bitflags macro definitions prior to merge.
- Exception process: Submit an architectural request demonstrating why bitflags is unsuitable for a specific low-level data representation.
- Exception process: Obtain approval from module maintainers before using alternative flag representations.
