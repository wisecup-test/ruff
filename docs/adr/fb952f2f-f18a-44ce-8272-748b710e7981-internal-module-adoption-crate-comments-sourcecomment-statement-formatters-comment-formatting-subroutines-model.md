---
version: 2
name: fb952f2f-f18a-44ce-8272-748b710e7981-internal-module-adoption-crate-comments-sourcecomment-statement-formatters-comment-formatting-subroutines-model
description: "Internal Module Adoption: crate::comments::SourceComment: Statement Formatters Comment Formatting Subroutines Model"
metadata:
  actual:
    adr_id: fb952f2f-f18a-44ce-8272-748b710e7981
    status: accepted
    candidate_group_id: 4662d6d5-19ca-4c03-9935-b74cdda04fbe
    evidence:
      source: deep
  scope:
    root: crates/ruff_python_formatter
    paths:
      - src/comments/**
      - src/statement/**
---

# Internal Module Adoption: crate::comments::SourceComment: Statement Formatters Comment Formatting Subroutines Model

Date: 2025-05-18
Deciders: Detection Pipeline (automated)

## Scope Paths

Root: `crates/ruff_python_formatter`

Applies to:
- `src/comments/**`
- `src/statement/**`

## Context

- AST statements frequently contain non-semantic source trivia including leading, trailing, and inter-branch comments that must be preserved during code formatting.
- Multiple statement formatters require specialized handling for comments situated between alternate branches and compound clauses.
- Direct token manipulation within individual statement formatters causes fragmented comment handling and placement inconsistencies across syntax boundaries.

## Problem Statement

Python AST nodes do not natively retain comments as first-class syntax children, leading to risk of dropped, misaligned, or incorrectly parenthesized comment trivia when statement formatters restructure complex compound statements.

## Decision

- **R-FB952F2F-001** MUST: Statement formatters and comment formatting subroutines MUST model and process source code comment trivia through the crate::comments::SourceComment abstraction rather than raw token manipulation or unparsed string slices.

## Policy Block

In scope:

- All AST statement formatters and dedicated comment formatting submodules in the formatting engine.

Out of scope:

- Parsing stages where lexical tokens have not yet been associated with AST statement ranges.

## Rationale

- The intermediate representation evidence confirms that statement formatters across try-except and with blocks coordinate with comment modules via crate::comments::SourceComment.
- Encapsulating comments in a dedicated domain representation allows consistent application of comment width pragmas, branch comment distribution, and range queries across statement implementations.

## Consequences

Positive:

- Centralizes trivia and comment placement logic into a uniform domain model across all statement formatting routines.
- Ensures consistent comment spacing, boundary alignment, and pragma handling across complex multi-branch control flow structures.
- Decouples primary AST formatting logic from raw token scanning details.

Negative:

- Introduces an intermediate representation layer that requires lifecycle coordination between AST nodes and comment structures.
- Requires syntax node formatter authors to learn and adhere to comment query helpers rather than formatting nodes in isolation.

## Alternatives

- Formatting comments as raw unparsed token sequences directly in statement formatters (rejected)
  Rejected because: Couples statement formatting tightly to lexical scanner tokens and duplicates comment placement rules across every AST statement type.
  When valid: Only viable in lightweight single-pass token printers that lack an AST representation.
- Attaching comments directly as child fields on primary AST statement nodes (rejected)
  Rejected because: Pollutes core syntax tree node structures and breaks standard AST visitor abstractions with formatting-only trivia.
  When valid: Valid when the compiler AST parser natively models comments as first-class syntax nodes throughout compilation.

## Risks

- Incorrect comment range calculation or association leading to comment duplication or omission during statement restructuring.
  Mitigation: Maintain comprehensive formatting test suites covering comment placement around control-flow branches, trailing pragmas, and nested suites.
  Owner: Engineering Team

## Implementation Notes

- DISCOVERY POLICY (MANDATORY): This ADR omits all tool names, file names, commands, package managers, and version numbers. The consumer MUST derive them from the project repository.

LOCK-VERSION GROUNDING (MANDATORY) — before writing code that uses a versioned library, execute in order:
1. Find the dependency manifest in the repo. It declares ranges, not installed versions.
2. Identify the build tool from the manifest.
3. Inspect the repository lock or resolution artifact to determine the exact resolved version. This artifact is authoritative; build-tool output only verifies the active environment matches it.
4. Look up the official documentation, changelog, or public API reference for that exact version. Do not use training-data recall — fetch or search the public internet for version-specific docs.
5. Confirm every API, class, or function you will call exists in that exact version's documentation before using it.
6. For version-sensitive behavior, re-run steps 3-5 per dependency at point of use.
- Query comment formatting helpers at statement boundaries rather than attempting manual indentation arithmetic on comment text.
- Maintain node level and suite kind alignment when emitting formatted comment blocks within nested branches.

## Continuation Context

Verify commands:

- Discover the workspace test runner from the repository manifest and execute the automated test suite targeting statement and comment formatting.
- Discover the repository static analysis and formatting verification scripts to confirm conformity with comment handling rules.

Accept when:

- All automated regression tests for syntax statement and comment formatting pass without failure.
- Source comment positioning remains deterministic across statement and branch boundaries without losing trivia ranges.

## Enforcement

- Verified by: Automated integration test suites verifying comment retention and formatting idempotency.
- Verified by: Peer review during formatter rule contributions to ensure direct token manipulation is not introduced in statement formatting routines.
- Violation handling: Pull requests that bypass the shared comment abstraction or format comments as raw text will be blocked by review and required to refactor.
- Exception process: Exceptions require architectural review and must demonstrate that the syntax construct cannot represent its trivia through the shared comment model.
