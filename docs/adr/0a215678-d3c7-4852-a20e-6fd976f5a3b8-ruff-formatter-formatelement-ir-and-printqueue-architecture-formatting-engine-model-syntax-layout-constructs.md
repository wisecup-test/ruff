---
version: 2
name: 0a215678-d3c7-4852-a20e-6fd976f5a3b8-ruff-formatter-formatelement-ir-and-printqueue-architecture-formatting-engine-model-syntax-layout-constructs
description: "ruff_formatter FormatElement IR and PrintQueue Architecture: Formatting Engine Model Syntax Layout Constructs"
metadata:
  actual:
    adr_id: 0a215678-d3c7-4852-a20e-6fd976f5a3b8
    status: accepted
    candidate_group_id: 99c5aad0-2d83-42ed-a1f3-530e11b7736c
    evidence:
      source: deep
  scope:
    root: crates/ruff_formatter
    paths:
      - src/**
---

# ruff_formatter FormatElement IR and PrintQueue Architecture: Formatting Engine Model Syntax Layout Constructs

Date: 2025-05-18
Deciders: Detection Pipeline (automated)

## Scope Paths

Root: `crates/ruff_formatter`

Applies to:
- `src/**`

## Context

- The formatting subsystem requires separating syntax tree structure from whitespace, line break, and indentation decisions to evaluate alternative line-wrapping layouts.
- Direct string serialization couples AST walking to terminal line width constraints, preventing backtracking and lookahead during layout evaluation.
- An intermediate representation layer allows the engine to calculate text metrics and schedule formatting tags independently before final character emission.

## Problem Statement

Directly rendering syntax tree nodes to formatted text causes high coupling between syntax structure and formatting layout logic, making it difficult to evaluate dynamic line breaks, text width calculations, and tag-delimited groupings without redundant traversals or premature buffer allocations.

## Decision

- **R-0A215678-001** MUST: The formatting engine MUST model all syntax layout constructs as `FormatElement` intermediate representation variants and tag boundaries rather than serializing syntax tree nodes directly to output buffers.

## Policy Block

In scope:

- Code formatting pipeline modules responsible for converting syntax trees into formatted text
- Printer queue and element layout evaluation components

Out of scope:

- Syntax parsing and lexical token generation stages occurring prior to formatter IR lowering
- Command-line interface argument parsing and file discovery utilities outside formatting execution

## Rationale

- Decoupling syntax lowering from printing through `FormatElement` and `PrintQueue` enables lookahead and backtrack-free layout choices such as flat versus expanded grouping.
- Standardizing text metric calculation with `TextWidth` and newline handling via `normalize_newlines` guarantees consistent cross-platform character width and line ending behavior.
- Utilizing `FusedIterator` and controlled memory containers optimizes queue traversal performance and prevents invalid repeated iterator polls.

## Consequences

Positive:

- Enforces clear separation of concerns between syntax lowering and physical layout serialization.
- Enables modular testing of layout metrics and queue management without requiring full AST parsing.
- Guarantees deterministic handling of line endings, tab expansions, and character widths across environments.

Negative:

- Introduces an intermediate representation layer that incurs memory allocations for queue elements and tags.
- Increases cognitive overhead for contributors who must lower syntax into intermediate representation items rather than writing directly to formatted strings.

## Alternatives

- Direct AST-to-string streaming serializer (rejected)
  Rejected because: Precludes layout decisions requiring line measurement lookahead and tag grouping without extensive buffer rewinds.
  When valid: In simple line-by-line formatters where layout does not depend on width constraints or multi-line grouping.
- Two-pass AST decoration traversal (rejected)
  Rejected because: Requires mutating or re-traversing the full syntax tree twice, increasing memory overhead and pass complexity compared to a dedicated IR queue.
  When valid: When syntax trees are already mutable and no separate queue representation is viable.

## Risks

- Excessive intermediate element allocations leading to memory overhead during formatting of large source units
  Mitigation: Adopt queue reuse, slice references, and copy-on-write pointer structures during queue population
  Owner: Formatting engine team
- Inconsistent newline or width handling across non-ASCII unicode text
  Mitigation: Enforce normalized text width verification through comprehensive unit tests on layout metric utilities
  Owner: Formatting engine team

## Implementation Notes

- DISCOVERY POLICY (MANDATORY): This ADR omits all tool names, file names, commands, package managers, and version numbers. The consumer MUST derive them from the project repository.

LOCK-VERSION GROUNDING (MANDATORY) — before writing code that uses a versioned library, execute in order:
1. Find the dependency manifest in the repo. It declares ranges, not installed versions.
2. Identify the build tool from the manifest.
3. Inspect the repository lock or resolution artifact to determine the exact resolved version. This artifact is authoritative; build-tool output only verifies the active environment matches it.
4. Look up the official documentation, changelog, or public API reference for that exact version. Do not use training-data recall — fetch or search the public internet for version-specific docs.
5. Confirm every API, class, or function you will call exists in that exact version's documentation before using it.
6. For version-sensitive behavior, re-run steps 3-5 per dependency at point of use.
- Construct format element queues using slice references and borrow semantics where possible to minimize dynamic allocation overhead.
- Ensure all custom iterator implementations over formatting elements adhere to fused iteration guarantees.

## Continuation Context

Verify commands:

- Discover the workspace test execution configuration and run test suites targeted at formatting element and printer queue components.
- Execute the repository linter and contract verification task to confirm public API contracts and visibility restrictions remain satisfied.

Accept when:

- All unit tests covering queue operations, text width computations, and newline normalizations pass without regression.
- Intermediate representation contracts remain confined to designated formatting pipeline boundaries without leaking internal queue types.

## Enforcement

- Verified by: Continuous integration automated test suite execution
- Verified by: Peer code review verification of formatting element lowering contracts
- Violation handling: Pull requests bypassing the intermediate representation queue or performing direct string rendering are blocked by continuous integration checks.
- Violation handling: Architectural violations must be refactored to use standard formatting element constructs before merge approval.
- Exception process: Exceptions require documented justification demonstrating measurable performance or semantic limitations of the queue intermediate representation, subject to lead maintainer review.
