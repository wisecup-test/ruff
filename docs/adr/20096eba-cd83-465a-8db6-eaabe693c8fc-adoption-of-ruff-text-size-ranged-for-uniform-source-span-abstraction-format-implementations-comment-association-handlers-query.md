---
version: 2
name: 20096eba-cd83-465a-8db6-eaabe693c8fc-adoption-of-ruff-text-size-ranged-for-uniform-source-span-abstraction-format-implementations-comment-association-handlers-query
description: "Adoption of ruff_text_size::Ranged for Uniform Source Span Abstraction: Format Implementations Comment Association Handlers Query"
metadata:
  actual:
    adr_id: 20096eba-cd83-465a-8db6-eaabe693c8fc
    status: accepted
    candidate_group_id: bd9f8302-3090-43eb-bd7c-26c9ec2a0f10
    evidence:
      source: deep
  scope:
    root: crates/ruff_python_formatter
    paths:
      - src/**
---

# Adoption of ruff_text_size::Ranged for Uniform Source Span Abstraction: Format Implementations Comment Association Handlers Query

Date: 2025-05-18
Deciders: Detection Pipeline (automated)

## Scope Paths

Root: `crates/ruff_python_formatter`

Applies to:
- `src/**`

## Context

- Formatting logic across syntax tree nodes requires exact source coordinates to slice raw text, compute relative indentation, and place comments accurately.
- Direct access to internal range fields across heterogeneous syntax representations causes inconsistent offset querying and duplicates coordinate extraction logic.
- The codebase centralizes text coordinate operations in the ruff_text_size library module to provide a consistent range query interface.
- Multiple formatting submodules and comment processors share dependency on ruff_text_size::Ranged to query node boundaries uniformly.

## Problem Statement

Heterogeneous syntax tree structures and trivia nodes track source code positions through varying internal data representations. Formatting and comment-positioning modules require a standardized interface to query start, end, and range spans without coupling formatting passes to concrete AST struct field layouts.

## Decision

- **R-20096EBA-001** MUST: Format implementations and comment association handlers MUST query source coordinates exclusively through the range method of ruff_text_size::Ranged rather than reading raw struct offset fields directly.

## Policy Block

In scope:

- All formatting implementations, AST node formatters, trivia handlers, and comment association modules within the formatting engine.
- Shared syntax tree definitions and intermediate representation structures that define source text spans.

Out of scope:

- Pure formatting layout primitives and line-wrapping generators that operate entirely on abstracted formatting elements without inspecting source text coordinates.
- External integration layers that receive fully formatted output text.

Exceptions:

- **EXC-20-001** Formatting synthetic nodes generated entirely in-memory without corresponding source text spans
  Approval: Architectural review by lead maintainers
  Documentation: Document synthetic node justification and fallback range behavior in code comments

## Rationale

- Adopting ruff_text_size::Ranged establishes a single uniform contract for span queries across all statement and expression formatting modules, as observed across multiple AST implementations.
- Trait-based range querying decouples formatting passes from the physical storage representation of node offsets in memory.
- Centralizing coordinate primitives eliminates duplicated range arithmetic across trivia, comments, and syntax formatters.

## Consequences

Positive:

- Provides a uniform, predictable interface for all span queries across the formatting codebase.
- Enables generic formatting utilities that can operate on any syntax node implementing ruff_text_size::Ranged.
- Prevents discrepancies between comment placement calculations and AST node formatting logic.

Negative:

- Creates a tight architectural dependency on the ruff_text_size module across all formatting components.
- Requires all newly introduced syntax constructs to implement the coordinate trait before formatting integration can occur.

## Alternatives

- Direct field access on concrete syntax tree structs (rejected)
  Rejected because: Couples formatting algorithms to physical struct layouts and prevents writing generic span-processing helpers.
  When valid: In minimal single-pass compilers where syntax nodes share identical fixed struct definitions and trivia mapping is absent.
- Bespoke range accessor methods per syntax category (rejected)
  Rejected because: Fragments the coordinate query interface, increasing cognitive overhead and code duplication across syntax categories.
  When valid: When syntax categories operate in fundamentally incompatible coordinate spaces that cannot share a common range abstraction.

## Risks

- Coordinate abstraction overhead or memory layout friction if range types diverge from AST representations.
  Mitigation: Ensure the coordinate module types remain zero-cost wrappers over primitive integer offsets and enforce zero-allocation range queries.
  Owner: engineering team
- Breaking API changes across coordinated workspace modules when coordinate trait definitions evolve.
  Mitigation: Lock module versions in repository lock artifacts and run comprehensive automated integration suites on coordinate interface updates.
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
- Ensure newly declared syntax structures and token wrappers implement the coordinate trait so that comment attachment and formatting algorithms operate seamlessly across them.
- Utilize generic trait bounds on helper routines when formatting sequences or delimited items to maintain polymorphism over heterogeneous AST element types.

## Continuation Context

Verify commands:

- Discover and run the repository build validation script to ensure all syntax nodes satisfy coordinate trait constraints.
- Discover and execute the repository unit and snapshot test suites to verify that formatting range calculations and comment alignments match expected outputs.

Accept when:

- All AST nodes and syntax elements queried for boundaries implement ruff_text_size::Ranged without compiler warnings or type errors.
- Snapshot and formatting regression test suites pass across all syntax formatting modules.

## Enforcement

- Verified by: Continuous integration test passes enforcing trait implementations and snapshot match.
- Verified by: Automated static analysis and compiler trait adherence verification.
- Verified by: Code review validation for any new AST construct or formatting handler.
- Violation handling: Pull requests introducing direct coordinate field access or missing coordinate trait implementations will be blocked at compile time or during automated review.
- Violation handling: Code review rejections requiring refactoring to use the standardized coordinate trait interface.
- Exception process: Exceptions must be requested via issue tracker and approved by the architecture review team with documented justification.
