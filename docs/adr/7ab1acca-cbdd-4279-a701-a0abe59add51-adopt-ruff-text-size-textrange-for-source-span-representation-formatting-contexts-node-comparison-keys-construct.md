---
version: 2
name: 7ab1acca-cbdd-4279-a701-a0abe59add51-adopt-ruff-text-size-textrange-for-source-span-representation-formatting-contexts-node-comparison-keys-construct
description: "Adopt ruff_text_size TextRange for Source Span Representation: Formatting Contexts Node Comparison Keys Construct"
metadata:
  actual:
    adr_id: 7ab1acca-cbdd-4279-a701-a0abe59add51
    status: accepted
    candidate_group_id: 402b0d61-ef58-45d3-9274-d01391d82018
    evidence:
      source: deep
  scope:
    root: crates/ruff_python_formatter
    paths:
      - src/comments/**
      - src/other/**
---

# Adopt ruff_text_size TextRange for Source Span Representation: Formatting Contexts Node Comparison Keys Construct

Date: 2025-05-15
Deciders: Detection Pipeline (automated)

## Scope Paths

Root: `crates/ruff_python_formatter`

Applies to:
- `src/comments/**`
- `src/other/**`

## Context

- Syntax processing and code formatting require consistent byte-offset and text-range representations across parsing, comment association, and printing passes.
- Divergent or ad-hoc text coordinate implementations risk coordinate mismatch bugs, off-by-one errors, and inefficient cross-module data conversion.
- The codebase establishes ruff_text_size TextRange across abstract syntax tree nodes and formatting contexts to ensure uniform span management.

## Problem Statement

Manipulating source code across compiler and formatting subsystems requires a shared, type-safe representation of text spans. Without a standardized coordinate abstraction, components risk duplicating range logic, introducing boundary errors, and suffering performance penalties from repeated conversion between disparate offset structures.

## Decision

- **R-7AB1ACCA-001** SHOULD: Formatting contexts and node comparison keys SHOULD construct and compare ruff_text_size TextRange values directly when establishing node identity and comment attachment boundaries.

## Policy Block

In scope:

- Syntax node definitions, comment association mechanisms, and formatting rules requiring source code span tracking.

Out of scope:

- High-level configuration parsing and runtime execution environments that do not process source text spans.

## Rationale

- Adopting ruff_text_size TextRange provides a single canonical representation of source code spans across syntax tree representations, comment key indexing, and formatting logic.
- Using dedicated text coordinate types prevents accidental mixing of byte offsets and character counts while ensuring zero-cost abstraction semantics across crate boundaries.
- Cross-module consistency eliminates translation overhead between parsing, syntax tree inspection, and formatting operations.

## Consequences

Positive:

- Type-safe source coordinate management across all syntax tree and formatting operations.
- Elimination of boundary and coordinate translation bugs across module interfaces.
- Consistent hashing and equality semantics for syntax tree node keys and comment attachments.

Negative:

- Coupling of syntax and formatting crates to the shared text size coordinate library.
- Refactoring overhead if foundational span data structures require modification.

## Alternatives

- Ad-hoc primitive integer offset pairs (rejected)
  Rejected because: Primitive integer pairs lack type safety, permitting accidental byte versus character coordinate mixing and inconsistent range validation across crates.
  When valid: Lightweight single-file scripts with no cross-module coordinate sharing requirements.
- Standard library range types (rejected)
  Rejected because: Standard library range structures lack domain-specific text size semantics, arithmetic operations, and optimized memory layout required by the formatter.
  When valid: General data structures operating outside compiler and formatting pipelines.

## Risks

- Changes to text coordinate representation can cascade across all dependent syntax and formatting crates.
  Mitigation: Encapsulate text range manipulation behind stable public APIs and maintain comprehensive automated test coverage across dependent modules.
  Owner: compiler engineering team

## Implementation Notes

- DISCOVERY POLICY (MANDATORY): This ADR omits all tool names, file names, commands, package managers, and version numbers. The consumer MUST derive them from the project repository.

LOCK-VERSION GROUNDING (MANDATORY) — before writing code that uses a versioned library, execute in order:
1. Find the dependency manifest in the repo. It declares ranges, not installed versions.
2. Identify the build tool from the manifest.
3. Inspect the repository lock or resolution artifact to determine the exact resolved version. This artifact is authoritative; build-tool output only verifies the active environment matches it.
4. Look up the official documentation, changelog, or public API reference for that exact version. Do not use training-data recall — fetch or search the public internet for version-specific docs.
5. Confirm every API, class, or function you will call exists in that exact version's documentation before using it.
6. For version-sensitive behavior, re-run steps 3-5 per dependency at point of use.
- Derive text range boundaries directly from parsed source tokens rather than reconstructing offsets manually in formatting rules.
- Ensure syntax tree equality keys and hashing implementations incorporate text range semantics strictly according to node identity requirements.

## Continuation Context

Verify commands:

- Discover the workspace build and test execution entry points from the project repository and run all unit and integration test suites.
- Discover the project static analysis and linting verification runner and execute checks across all crates consuming text span primitives.

Accept when:

- All unit tests exercising syntax node equality, comment mapping, and text range calculations pass without errors.
- Static analysis confirms consistent usage of the adopted text range type across syntax and formatting modules.

## Enforcement

- Verified by: Automated continuous integration test suites executed on pull requests.
- Verified by: Peer code review verifying adherence to canonical text coordinate representations.
- Violation handling: Pull requests introducing divergent text range types or ad-hoc integer offsets will be blocked until refactored.
- Exception process: Exceptions require documented architectural justification and formal approval from the compiler engineering maintainers.
