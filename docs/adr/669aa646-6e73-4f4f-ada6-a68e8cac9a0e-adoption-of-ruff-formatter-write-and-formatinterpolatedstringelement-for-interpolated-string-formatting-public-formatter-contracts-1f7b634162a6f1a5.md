---
version: 2
name: 669aa646-6e73-4f4f-ada6-a68e8cac9a0e-adoption-of-ruff-formatter-write-and-formatinterpolatedstringelement-for-interpolated-string-formatting-public-formatter-contracts-1f7b634162a6f1a5
description: "Adoption of ruff_formatter::write and FormatInterpolatedStringElement for Interpolated String Formatting: Public Formatter Contracts Representing Interpolated String"
metadata:
  actual:
    adr_id: 669aa646-6e73-4f4f-ada6-a68e8cac9a0e
    status: accepted
    candidate_group_id: 1d803a98-c036-4d1b-ad19-21bab424c5d9
    evidence:
      source: deep
  scope:
    root: crates/ruff_python_formatter
    paths:
      - src/other/**
---

# Adoption of ruff_formatter::write and FormatInterpolatedStringElement for Interpolated String Formatting: Public Formatter Contracts Representing Interpolated String

Date: 2025-05-18
Deciders: Detection Pipeline (automated)

## Scope Paths

Root: `crates/ruff_python_formatter`

Applies to:
- `src/other/**`

## Context

- Multiple string constructs share identical structural requirements for formatting nested interpolated expressions and literal string parts.
- Direct, repetitive implementation of token and expression formatting across distinct string types leads to divergent formatting output and maintenance overhead.
- The formatter architecture utilizes ruff_formatter::write as the central serialization mechanism alongside FormatInterpolatedStringElement to provide unified element-level formatting logic.

## Problem Statement

Formatting multiple variants of interpolated strings independently risks semantic divergence, inconsistent quote and brace handling, and code duplication across syntax node formatting routines.

## Decision

- **R-669AA646-001** SHOULD: Public formatter contracts representing interpolated string structures SHOULD expose dedicated formatting structures that encapsulate their specific prefix and quote conventions while sharing the underlying element formatter.

## Policy Block

In scope:

- Syntax formatting components responsible for rendering interpolated, templated, or formatted string AST structures.

Out of scope:

- Non-interpolated static string literal formatters and general expression formatters that do not contain interpolation elements.

## Rationale

- Reusing FormatInterpolatedStringElement across distinct interpolated string types guarantees uniform whitespace, expression, and delimiter layout across the formatting engine.
- Directing stream serialization through ruff_formatter::write ensures consistent propagation of formatting context, comments, and line break constraints.
- Centralizing element-level formatting logic in a shared module minimizes defect surface area and simplifies maintenance when upstream grammar specifications evolve.

## Consequences

Positive:

- Consistent layout and indentation rules applied identically across all interpolated string variants.
- Reduced duplication in complex string element parsing, quote escaping, and expression formatting.
- Centralized maintenance point for string element layout adjustments.

Negative:

- Coupling of distinct string formatting constructs to the shared FormatInterpolatedStringElement implementation.
- Added abstraction overhead for string types that only require minimal interpolation capabilities.

## Alternatives

- Independent string element formatting routines implemented locally within each string formatter module (rejected)
  Rejected because: Duplicating string element logic causes divergence in escaping, expression spacing, and comment placement between string varieties.
  When valid: Valid only if string variants have completely incompatible semantic and lexical structures that share no common token formats.
- Monolithic string formatter handling all string types via internal conditional branches (rejected)
  Rejected because: A single monolithic formatter increases cyclomatic complexity and violates separation of concerns between distinct syntax nodes.
  When valid: Valid when syntax tree definitions collapse all string variants into an identical unified node type.

## Risks

- Modifications to FormatInterpolatedStringElement could inadvertently cause formatting regressions across multiple string types.
  Mitigation: Ensure comprehensive regression test coverage across all string construct variants before modifying shared element formatting logic.
  Owner: engineering team
- Incompatible formatting options required by emerging string syntax variants might complicate the shared element formatter interface.
  Mitigation: Design the shared formatter interface with extensible configuration parameters to accommodate variant-specific needs without branching.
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
- Locate the shared string element formatting definitions within the formatting framework module hierarchy to inspect required parameter signatures and formatting trait implementations.
- Invoke ruff_formatter::write inside the format method implementation of string formatters to dispatch formatting elements into the active formatting context.

## Continuation Context

Verify commands:

- Discover and run the project formatting test suite through the repository build and test automation framework.
- Discover and execute syntax verification and round-trip parsing test suites to verify that formatted string outputs remain parseable and semantically equivalent.

Accept when:

- All unit and snapshot test suites for string formatters pass without divergence in formatting expectations.
- String formatting components invoke FormatInterpolatedStringElement and ruff_formatter::write without bypassing the shared element formatting interface.

## Enforcement

- Verified by: Automated continuous integration test suites executing formatter validation and snapshot regression checks.
- Verified by: Peer code review confirming proper delegation to shared element formatting abstractions.
- Violation handling: Pull requests introducing divergent or ad-hoc string element formatting logic will be blocked until refactored to use FormatInterpolatedStringElement.
- Exception process: Exceptions must be documented with an architectural justification explaining why the shared element formatter cannot accommodate the syntax variant, subject to engineering lead approval.
