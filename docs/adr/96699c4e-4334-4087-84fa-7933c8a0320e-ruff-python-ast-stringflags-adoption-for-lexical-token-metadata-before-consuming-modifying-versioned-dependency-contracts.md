---
version: 2
name: 96699c4e-4334-4087-84fa-7933c8a0320e-ruff-python-ast-stringflags-adoption-for-lexical-token-metadata-before-consuming-modifying-versioned-dependency-contracts
description: "ruff_python_ast StringFlags Adoption for Lexical Token Metadata: Before Consuming Modifying Versioned Dependency Contracts"
metadata:
  actual:
    adr_id: 96699c4e-4334-4087-84fa-7933c8a0320e
    status: accepted
    candidate_group_id: dccfe761-aeee-4e77-82bd-846a0e3bf4e8
    evidence:
      source: deep
  scope:
    root: crates/ruff_python_parser
    paths:
      - src/**
---

# ruff_python_ast StringFlags Adoption for Lexical Token Metadata: Before Consuming Modifying Versioned Dependency Contracts

Date: 2025-05-18
Deciders: Detection Pipeline (automated)

## Scope Paths

Root: `crates/ruff_python_parser`

Applies to:
- `src/**`

## Context

- Lexical parsing of Python source code requires tracking complex string modifiers including raw prefixes, format string markers, quotation styles, and unicode escape directives.
- Multiple parsing modules—including the primary lexical scanner and specialized interpolated string handlers—must communicate token metadata without data loss or translation skew.
- Adopting the centralized ruff_python_ast module for StringFlags establishes a single source of truth for string token characteristics across the compilation pipeline.

## Problem Statement

String tokenization across standard and interpolated string constructs risks divergence and redundant translation layers if the lexer, sub-parsers, and abstract syntax tree structures maintain independent representations of string prefixes, quote formats, and lexical flags.

## Decision

- **R-96699C4E-001** MUST: Before consuming or modifying versioned dependency contracts from workspace modules or external libraries, the developer MUST discover the project manifest and resolve the exact locked version from the repository resolution artifact.

## Policy Block

In scope:

- Lexical analysis token generation and string scanning modules.
- Interpolated string parsing and string modifier handling routines.

Out of scope:

- Non-string token scanning where string modifier metadata is structurally inapplicable.
- Modules operating exclusively on post-AST semantic representations where token-level flags have been fully lowered.

## Rationale

- Reusing ruff_python_ast::StringFlags directly within the lexer guarantees that token flags map one-to-one with AST node attributes without runtime conversion overhead.
- Bitflag representations preserve cache-friendly token sizes while accommodating permutations of raw, formatted, and unicode string prefixes.
- Shared flag definitions enable unified snapshot testing across diverse string variants and error conditions.

## Consequences

Positive:

- Eliminates redundant flag translations by unifying lexical and AST string metadata into a single canonical representation.
- Preserves compact token memory layout by utilizing bitflag combinations for quotes, prefixes, and interpolation flags.
- Ensures consistent error classification and snapshot validation across standard strings and interpolated strings.

Negative:

- Introduces a compile-time coupling from lexical analysis modules to the abstract syntax tree module.
- Changes to string prefix syntax require coordinated updates to shared AST flag definitions before lexer adjustments can be completed.

## Alternatives

- Lexer-Private String Flag Enumeration (rejected)
  Rejected because: Creating independent string flag definitions within the lexer necessitates bidirectional translation mapping between token flags and AST flags, adding maintenance overhead and risk of divergence as new language prefix variants are introduced.
  When valid: When the lexical analysis engine must remain entirely decoupled from any downstream abstract syntax tree structures or needs to be distributed as an isolated standalone scanner.
- Ad-Hoc Boolean Tuples and Disjoint Token Types (rejected)
  Rejected because: Decomposing string properties into separate token types or multi-field boolean structs increases token memory footprints and complicates token handling across format specifications.
  When valid: When parsing languages with minimal string prefix variations where bitflag encoding adds unnecessary complexity.

## Risks

- Direct coupling between the lexer package and the abstract syntax tree module could cause circular dependencies if AST structures depend on lexer internals.
  Mitigation: Isolate shared data types such as StringFlags into base definition units within the AST module that contain no dependencies on lexical scanner state.
  Owner: engineering team
- Flag bit exhaust or ABI breakage when introducing new string prefixes or interpolation kinds across language specification revisions.
  Mitigation: Ensure flag definitions use explicit bitwidth types and enforce comprehensive snapshot testing of token flag outputs across all string variants.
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
- Inspect the discovered module definitions within the abstract syntax tree package to verify the bitflag layout and flag predicate methods before implementing token construction logic.
- Verify that all newly introduced string prefix combinations emit tokens with matching flag values verified against snapshot test suites.

## Continuation Context

Verify commands:

- Discover the workspace build and test runner from the project manifest and execute the test suite targeting the lexical analysis package.
- Execute the repository's configured static analyzer and linter via the workspace task discovery mechanism to ensure no duplicate flag definitions are introduced.

Accept when:

- All unit tests and snapshot regression suites for lexical token scanning pass with zero errors.
- Static verification confirms token construction references the centralized AST flag definitions without compilation errors or type mismatches.

## Enforcement

- Verified by: Continuous integration test suites executing unit and snapshot verification for lexical token output.
- Verified by: Peer code review confirming adherence to centralized flag contracts across parsing submodules.
- Violation handling: Pull requests introducing private string flag representations or bypassing centralized flag contracts are rejected during code review and fail automated verification.
- Exception process: Architecture review and technical lead approval documented via an explicit amendment to this decision record prior to introducing alternative token flag architectures.
