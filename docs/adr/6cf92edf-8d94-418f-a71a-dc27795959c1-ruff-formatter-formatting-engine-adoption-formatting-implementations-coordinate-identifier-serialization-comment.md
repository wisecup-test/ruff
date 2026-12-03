---
version: 2
name: 6cf92edf-8d94-418f-a71a-dc27795959c1-ruff-formatter-formatting-engine-adoption-formatting-implementations-coordinate-identifier-serialization-comment
description: "ruff_formatter Formatting Engine Adoption: Formatting Implementations Coordinate Identifier Serialization Comment"
metadata:
  actual:
    adr_id: 6cf92edf-8d94-418f-a71a-dc27795959c1
    status: accepted
    candidate_group_id: 83223966-8760-41fe-b6f5-935e39f50237
    evidence:
      source: deep
  scope:
    root: crates/ruff_python_formatter
    paths:
      - src/other/**
      - src/statement/**
---

# ruff_formatter Formatting Engine Adoption: Formatting Implementations Coordinate Identifier Serialization Comment

Date: 2025-05-18
Deciders: Detection Pipeline (automated)

## Scope Paths

Root: `crates/ruff_python_formatter`

Applies to:
- `src/other/**`
- `src/statement/**`

## Context

- Syntax formatting across varied abstract syntax tree constructs requires deterministic layout and emission semantics.
- Direct string formatting across separate syntactic structures leads to divergent formatting behaviors and uncoordinated comment placement.
- Multiple formatting modules within the codebase standardize on ruff_formatter::write to drive formatted output generation.

## Problem Statement

Abstract syntax tree serialization requires a unified formatting stream capable of managing whitespace, comments, and delimiters without fragmented, manual string concatenation across disparate syntax tree handlers.

## Decision

- **R-6CF92EDF-001** SHOULD: Formatting implementations SHOULD coordinate identifier serialization and comment attachment through designated helper abstractions.

## Policy Block

In scope:

- Syntax formatting implementations processing abstract syntax tree nodes.
- Modules responsible for converting parsed syntax trees into formatted source code.

Out of scope:

- Syntax parsing modules that do not emit formatted source text.
- Diagnostic and linting modules that analyze abstract syntax trees without formatting.

## Rationale

- Standardizing text emission through ruff_formatter::write establishes uniform formatting semantics and consistent whitespace handling across all syntax node formatters.
- Enforcing structured formatting contracts decouples tree traversal logic from underlying text emission and buffer management.
- Abstracting identifier and comment formatting through dedicated helpers ensures consistent source layout across diverse statement and expression boundaries.

## Consequences

Positive:

- Centralized formatting logic ensures consistent source layout and whitespace handling across all syntax nodes.
- Structured formatting contracts simplify reasoning about comment placement and line wrapping.
- Unified stream emission through ruff_formatter::write improves formatting performance by avoiding intermediate string allocations.

Negative:

- Formatting logic is coupled directly to the internal abstractions of ruff_formatter.
- Adding formatting support for new syntax constructs requires implementing dedicated formatting contract structures.

## Alternatives

- Direct manual string concatenation in syntax node formatters (rejected)
  Rejected because: Manual concatenation causes inconsistent whitespace, uncoordinated comment attachment, and excessive intermediate memory allocations.
  When valid: Only in isolated script utilities that do not require layout guarantees.
- General-purpose pretty-printing serializer without a dedicated write stream (rejected)
  Rejected because: Lacks specialized control over comment attachment and line layout required for language-specific formatting.
  When valid: When outputting generic debug representations where exact formatting layout is unnecessary.

## Risks

- Deep coupling to ruff_formatter::write internal APIs may complicate upstream updates.
  Mitigation: Encapsulate formatting primitives within dedicated helper structures and verify formatting output with comprehensive test suites.
  Owner: engineering team
- Inconsistent handling of comments or delimiters across different node formatters.
  Mitigation: Enforce the use of shared identifier and comment formatting abstractions across all format implementations.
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
- Construct dedicated format struct contracts for syntax node types and invoke ruff_formatter::write within formatting methods.
- Coordinate identifier and comment serialization through shared formatting abstractions rather than ad-hoc offset calculations.

## Continuation Context

Verify commands:

- Discover and run the project test suite using the project build tool.
- Discover and run the project code verification scripts.

Accept when:

- All formatting test fixtures pass without discrepancies between actual and expected output.
- Code verification checks pass cleanly across all syntax formatting modules.

## Enforcement

- Verified by: Automated continuous integration test execution.
- Verified by: Peer code review verifying adherence to ruff_formatter::write usage patterns.
- Violation handling: Pull requests bypassing ruff_formatter::write or performing raw string concatenation must be blocked until refactored.
- Exception process: Exceptions require written technical rationale and approval from module maintainers.
