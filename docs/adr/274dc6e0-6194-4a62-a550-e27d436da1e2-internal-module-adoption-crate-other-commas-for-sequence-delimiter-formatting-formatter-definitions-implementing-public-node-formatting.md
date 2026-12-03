---
version: 2
name: 274dc6e0-6194-4a62-a550-e27d436da1e2-internal-module-adoption-crate-other-commas-for-sequence-delimiter-formatting-formatter-definitions-implementing-public-node-formatting
description: "Internal Module Adoption: crate::other::commas for Sequence Delimiter Formatting: Formatter Definitions Implementing Public Node Formatting"
metadata:
  actual:
    adr_id: 274dc6e0-6194-4a62-a550-e27d436da1e2
    status: accepted
    candidate_group_id: 47efc2d6-dc83-4284-8aed-39ca55c517ae
    evidence:
      source: deep
  scope:
    root: crates/ruff_python_formatter
    paths:
      - src/other/**
      - src/statement/**
---

# Internal Module Adoption: crate::other::commas for Sequence Delimiter Formatting: Formatter Definitions Implementing Public Node Formatting

Date: 2025-05-18
Deciders: Detection Pipeline (automated)

## Scope Paths

Root: `crates/ruff_python_formatter`

Applies to:
- `src/other/**`
- `src/statement/**`

## Context

- Formatting sequences of syntax elements separated by commas requires consistent spacing, line breaking, and trailing comma semantics across diverse grammar constructs.
- Independent implementations of delimiter rendering across statement and argument formatters lead to subtle layout divergences and redundant logic.
- The codebase establishes centralized internal modules to coordinate delimiter layout policies across syntax tree formatting contracts.

## Problem Statement

Without a unified module for comma placement, distinct syntax formatters risk implementing divergent policies for trailing commas, parenthesization interaction, and multi-line expansion, causing inconsistent source code presentation and increased maintenance overhead.

## Decision

- **R-274DC6E0-001** SHOULD: Formatter definitions implementing public node formatting contracts SHOULD derive standard formatting traits to maintain structural consistency across the formatting pipeline.

## Policy Block

In scope:

- Syntax tree formatting routines that handle comma-delimited sequences of expressions or items.
- Public formatting contract implementations generating structured source code output.

Out of scope:

- Single-element or atomic literal formatting routines that do not process lists or delimited sequences.
- Non-formatting AST traversal, linting, and parsing passes.

## Rationale

- Adopting crate::other::commas centralizes delimiter emission rules, ensuring identical comma behavior across statement items and argument lists.
- Reusing internal module abstractions reduces maintenance cost and decouples node-specific formatting logic from low-level separator mechanics.
- Static analysis of syntax formatters demonstrates consistent reliance on crate::other::commas across disparate grammar nodes.

## Consequences

Positive:

- Ensures consistent spacing, line wrapping, and trailing comma decisions across diverse syntax constructs.
- Eliminates duplicated delimiter placement and multi-line expansion logic across construct formatters.
- Isolates global comma formatting policies within a single module, simplifying future style updates.

Negative:

- Syntax formatters must conform to the interface contracts provided by crate::other::commas, restricting ad-hoc delimiter configurations.
- Modifications to the shared comma formatting module risk triggering layout regressions across multiple syntax construct formatters.

## Alternatives

- Manual per-node comma string emission (rejected)
  Rejected because: Leads to inconsistent trailing comma rules and duplicated layout logic across syntax formatters.
  When valid: When a syntax construct requires non-standard delimiter semantics incompatible with shared layout policies.
- Ad-hoc helper functions localized to individual formatter modules (rejected)
  Rejected because: Fragments formatting conventions and prevents centralized adjustments to global delimiter policies.
  When valid: During initial prototyping phases before shared abstractions are extracted into a common module.

## Risks

- Modifications to shared comma utilities could unintentionally alter formatting across unrelated syntax nodes.
  Mitigation: Comprehensive regression testing suites must be executed across all grammar constructs on module updates.
  Owner: engineering team
- Edge-case constructs with atypical delimiter wrapping requirements might be constrained by shared interfaces.
  Mitigation: Design the shared module interface with configurable extension points for specialized delimiter behavior.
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
- Integrate crate::other::commas directly into construct formatters when iterating over child syntax items to ensure uniform trailing delimiter handling.
- Ensure line-wrapping and parenthesization builders synchronize with comma placement when multi-line expansion occurs.

## Continuation Context

Verify commands:

- Discover and run the project formatting verification suite.
- Discover and execute test suites targeting syntax tree formatting.

Accept when:

- All discovered formatting verification and regression test suites pass without error.
- Delimiter placement in formatted sequences complies with standardized comma formatting rules without manual string literal injection.

## Enforcement

- Verified by: Automated continuous integration checks executing discovered formatting test suites.
- Verified by: Peer code review validating that sequence formatting delegates delimiter placement to crate::other::commas.
- Violation handling: Pull requests containing manual comma string generation or custom delimiter emission logic will be rejected during review.
- Exception process: Exceptions require documented architectural justification approved by maintainers when unique grammar constraints preclude standard comma handling.
