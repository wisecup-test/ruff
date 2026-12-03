---
version: 2
name: 2f1df76b-12f8-4c03-bcf8-c4cc5056755a-ruff-text-size-adoption-for-source-text-range-representation-before-implementing-changes-involving-versioned-library
description: "ruff_text_size Adoption for Source Text Range Representation: Before Implementing Changes Involving Versioned Library"
metadata:
  actual:
    adr_id: 2f1df76b-12f8-4c03-bcf8-c4cc5056755a
    status: accepted
    candidate_group_id: 701daf05-e96c-44bb-b874-0f609619ccd1
    evidence:
      source: deep
  scope:
    root: crates/ruff_formatter
    paths:
      - src/**
---

# ruff_text_size Adoption for Source Text Range Representation: Before Implementing Changes Involving Versioned Library

Date: 2025-05-18
Deciders: Detection Pipeline (automated)

## Scope Paths

Root: `crates/ruff_formatter`

Applies to:
- `src/**`

## Context

- Formatting engines and language diagnostic tools require accurate tracking of source code spans across parsing, formatting, and error emission.
- Representing source positions with primitive scalar pairs introduces risks of offset mismatches, improper slicing, and inconsistent span indexing.
- The codebase establishes ruff_text_size as the shared library for text measurement, providing dedicated types for ranges and offsets.
- Diagnostic structures and formatting operations rely on TextRange to enforce type safety and eliminate index arithmetic errors.

## Problem Statement

Managing source code positions and diagnostic spans using primitive integers or ad-hoc range types creates subtle off-by-one errors, inconsistent slicing logic, and tight coupling to byte-level representations. The architecture requires a standardized, type-safe representation for text ranges that unifies diagnostic reporting with core formatting operations.

## Decision

- **R-2F1DF76B-001** MUST: Before implementing changes involving versioned library dependencies, the consumer MUST inspect the repository dependency manifest and resolve the exact locked version from the lock artifact.

## Policy Block

In scope:

- Formatting pipeline modules handling source code ranges or text slicing.
- Diagnostic error structures that communicate source positions and syntax failures.

Out of scope:

- Internal intermediate formatting tokens that do not map to original source coordinates.
- Utility modules that do not process source text or diagnostic locations.

## Rationale

- Adopting ruff_text_size TextRange provides compile-time type safety over raw integer indices, eliminating source span corruption during formatting.
- Standardizing on a single range abstraction across diagnostics and formatting routines ensures uniform error reporting coordinates and simplifies downstream source mapping.
- The lightweight representation guarantees zero-cost abstraction semantics while enforcing consistent text measurement boundaries.

## Consequences

Positive:

- Eliminates primitive obsession by enforcing strong typing across all text range coordinates.
- Unifies diagnostic reporting interfaces with the formatting pipeline using consistent span metadata.
- Guarantees boundary safety and prevents invalid byte-index slicing operations during formatting.

Negative:

- Introduces an architectural dependency on the ruff_text_size library across all modules processing text locations.
- Requires converting third-party parser span representations into TextRange before integrating into formatting diagnostics.

## Alternatives

- Represent source spans as raw scalar integer offset pairs (rejected)
  Rejected because: Primitive scalar pairs lack compile-time boundary verification, invite off-by-one errors, and fail to provide domain-specific text measurement methods.
  When valid: In minimal standalone scripts or low-level foreign function interface boundaries with no dependency management.
- Define localized custom range structs within each individual formatting module (rejected)
  Rejected because: Creating module-specific range types prevents uniform diagnostic reporting and requires repetitive type conversions across internal crate boundaries.
  When valid: When modules are strictly isolated and do not exchange diagnostic or location data across boundaries.

## Risks

- Mismatched character encoding assumptions if source text is treated as raw byte offsets rather than standard text size units.
  Mitigation: Enforce strict text size boundary validation using library-provided range accessors across all text-processing routines.
  Owner: formatting core engineering team
- Coupling internal formatting diagnostic types to external library upgrades.
  Mitigation: Rely on the project lock artifact to freeze dependency versions and verify compatibility prior to dependency updates.
  Owner: formatting core engineering team

## Implementation Notes

- DISCOVERY POLICY (MANDATORY): This ADR omits all tool names, file names, commands, package managers, and version numbers. The consumer MUST derive them from the project repository.

LOCK-VERSION GROUNDING (MANDATORY) — before writing code that uses a versioned library, execute in order:
1. Find the dependency manifest in the repo. It declares ranges, not installed versions.
2. Identify the build tool from the manifest.
3. Inspect the repository lock or resolution artifact to determine the exact resolved version. This artifact is authoritative; build-tool output only verifies the active environment matches it.
4. Look up the official documentation, changelog, or public API reference for that exact version. Do not use training-data recall — fetch or search the public internet for version-specific docs.
5. Confirm every API, class, or function you will call exists in that exact version's documentation before using it.
6. For version-sensitive behavior, re-run steps 3-5 per dependency at point of use.
- Ensure all newly defined diagnostic structures encapsulate source ranges via TextRange to support accurate downstream source mapping and error rendering.
- When formatting syntax trees, rely on the established text range boundaries to slice source buffers without manual byte-offset recalculations.

## Continuation Context

Verify commands:

- Discover the workspace dependency manifest and execute compilation checks through the project build tool.
- Run the project test suite using the project build system to verify diagnostic formatting and range calculations.
- Execute workspace lint and static analysis commands to ensure no raw index arithmetic is introduced.

Accept when:

- All formatting and diagnostic modules compile cleanly using the standardized TextRange abstraction.
- Automated tests for diagnostic error generation and range slicing pass successfully across all test suites.
- Static analysis confirms that text range operations utilize library accessors rather than unvalidated raw index manipulation.

## Enforcement

- Verified by: Continuous integration builds validating type consistency and dependency resolution.
- Verified by: Automated test suites validating diagnostic range precision and formatting output.
- Verified by: Peer code review inspecting new diagnostic structures and formatting rules.
- Violation handling: Continuous integration failure on unapproved range representations or compilation errors.
- Violation handling: Code review rejection for any diagnostic or formatting logic that bypasses TextRange.
- Exception process: Submit an architectural exception request detailing the rationale for using alternative range representations.
- Exception process: Obtain formal sign-off from the formatting core engineering leads prior to merging.
