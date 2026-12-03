---
version: 2
name: 00b4fea3-44e6-48a6-87b1-96c1c9cb1863-ruff-python-trivia-cursor-adoption-for-lexical-trivia-and-token-inspection-before-modifying-introducing-components-utilizing-ruff
description: "ruff_python_trivia::Cursor Adoption for Lexical Trivia and Token Inspection: Before Modifying Introducing Components Utilizing Ruff"
metadata:
  actual:
    adr_id: 00b4fea3-44e6-48a6-87b1-96c1c9cb1863
    status: accepted
    candidate_group_id: 22eed092-43f7-4acc-9945-5f36ec8a7810
    evidence:
      source: deep
  scope:
    root: crates/ruff_linter
    paths:
      - src/comments/**
      - src/rules/**
---

# ruff_python_trivia::Cursor Adoption for Lexical Trivia and Token Inspection: Before Modifying Introducing Components Utilizing Ruff

Date: 2025-05-18
Deciders: Detection Pipeline (automated)

## Scope Paths

Root: `crates/ruff_linter`

Applies to:
- `src/comments/**`
- `src/rules/**`

## Context

- Linter rules frequently require inspection of source trivia, comments, and micro-syntactic structures that are omitted from standard AST node representations.
- Performing character-level inspection with regular expressions or multi-pass allocations degrades linting throughput.
- A standardized, zero-allocation cursor abstraction is required to safely navigate text slices and locate trivia boundaries.

## Problem Statement

Linting rules frequently need to inspect lexical trivia, such as comments, whitespace, and micro-syntax surrounding AST nodes, without incurring the overhead of re-tokenizing entire files or allocating intermediate strings through ad-hoc regular expressions.

## Decision

- **R-00B4FEA3-001** MUST: Before modifying or introducing components utilizing ruff_python_trivia::Cursor, engineers MUST inspect the repository lock artifact to determine the exact resolved dependency version and verify API compatibility.

## Policy Block

In scope:

- Linter rules and comment analysis modules requiring character-level traversal over source trivia, comments, or non-AST syntactic tokens.
- Helper functions extracting shebangs, docstring delimiters, or inline suppression comments.

Out of scope:

- High-level AST semantic analysis where node structure and type information are sufficient without inspecting raw trivia.
- Full-file initial lexing and AST parsing handled by dedicated parser crates.

## Rationale

- The IR evidence demonstrates consistent adoption of ruff_python_trivia::Cursor across five distinct lint rule and comment helper modules with 0.91 pattern strength.
- Using ruff_python_trivia::Cursor avoids heap allocations and provides reliable UTF-8 boundary management when walking source code slices.
- Consolidating trivia traversal under a shared cursor abstraction prevents divergent parsing quirks and maintains uniform linting semantics across rules.

## Consequences

Positive:

- Achieves zero-allocation character traversal across source code trivia, significantly reducing memory churn and execution latency.
- Standardizes whitespace, comment, and micro-syntax navigation across disparate linter rules.
- Preserves exact source coordinates and locator integration when inspecting non-AST tokens.

Negative:

- Imperative cursor manipulation requires more boilerplate code than declarative regex matching.
- Manual cursor navigation demands meticulous edge-case testing to avoid infinite loops or boundary miscalculations on malformed syntax.

## Alternatives

- Ad-hoc Regular Expression Matching (rejected)
  Rejected because: Regular expressions incur compilation overhead, necessitate heap allocations for capturing groups, and fail to provide zero-copy cursor tracking across character boundaries.
  When valid: Valid only for coarse top-level pattern pre-filtering where character offsets and trivia structure are irrelevant.
- Full Source Lexer Re-tokenization (rejected)
  Rejected because: Re-tokenizing full source files for localized trivia or comment inspection introduces substantial latency and redundant allocations across lint passes.
  When valid: Valid during initial full-file syntax tree generation where complete token streams are required.
- Direct Byte and Character Slice Indexing (rejected)
  Rejected because: Manual byte offset manipulation is prone to out-of-bounds panics, off-by-one errors, and inconsistent handling of multi-byte character boundaries.
  When valid: Valid only for fixed-length ASCII token prefixes with compile-time known lengths.

## Risks

- Potential infinite loops or boundary panics during imperative cursor advancing if termination conditions are improperly formulated.
  Mitigation: Enforce unit and snapshot test suites covering boundary conditions, empty strings, and malformed syntax.
  Owner: engineering team
- Logic duplication across multiple lint rules implementing similar whitespace or quotation scanning routines.
  Mitigation: Encapsulate repeated cursor traversal sequences into domain-specific helpers within shared utility modules.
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
- Initialize ruff_python_trivia::Cursor directly over borrowed source text slices or locator ranges to avoid intermediate allocations.
- Pair cursor navigation routines with snapshot testing to guarantee stability across varied comment styles, whitespace layouts, and quotation variations.

## Continuation Context

Verify commands:

- Discover and execute the project test suite covering unit and snapshot tests for modules utilizing trivia cursor scanning.
- Discover and execute the project static analysis and linting checks to ensure compliance with architectural boundaries and zero-allocation trivia scanning rules.

Accept when:

- All unit and snapshot test suites exercising trivia cursor traversal pass without error.
- Static analysis and linter checks verify that character-level scanning in lint rules adheres to ruff_python_trivia::Cursor usage conventions without ad-hoc regular expressions.

## Enforcement

- Verified by: Automated continuous integration checks running unit and snapshot test suites.
- Verified by: Peer code review verifying adherence to the ruff_python_trivia::Cursor traversal idiom in rule implementations.
- Violation handling: Pull requests introducing ad-hoc regex scanning or manual byte slicing for trivia traversal will be blocked during review.
- Violation handling: Violating modules must be refactored to employ ruff_python_trivia::Cursor before merge.
- Exception process: Submit an architectural review request detailing why ruff_python_trivia::Cursor cannot satisfy the specific tokenization or trivia scanning requirements.
- Exception process: Obtain approval from module maintainers prior to merging any alternative lexical scanning implementation.
