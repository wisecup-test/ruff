---
version: 2
name: 8d01dbce-3933-467d-8f48-adfe37ca816a-adoption-of-crate-comments-module-for-alternate-branch-comment-formatting-formatter-implementations-delegate-inner-comment-layout
description: "Adoption of crate::comments Module for Alternate Branch Comment Formatting: Formatter Implementations Delegate Inner Comment Layout"
metadata:
  actual:
    adr_id: 8d01dbce-3933-467d-8f48-adfe37ca816a
    status: accepted
    candidate_group_id: 530905b4-6485-4bde-ac01-951f400baaed
    evidence:
      source: deep
  scope:
    root: crates/ruff_python_formatter
    paths:
      - src/statement/**
---

# Adoption of crate::comments Module for Alternate Branch Comment Formatting: Formatter Implementations Delegate Inner Comment Layout

Date: 2025-05-14
Deciders: Detection Pipeline (automated)

## Scope Paths

Root: `crates/ruff_python_formatter`

Applies to:
- `src/statement/**`

## Context

- Compound syntax constructs containing alternate branches require deterministic comment placement between consecutive execution blocks.
- Default comment association logic risks attaching branch-preceding comments to the trailing lines of preceding suites rather than to the branch header.
- The codebase establishes a centralized comment handling module providing specialized routines for alternate branch comments.

## Problem Statement

Compound multi-branch statements introduce ambiguity in comment assignment when comments appear between a preceding body suite and a subsequent branch header. Without a standardized handling mechanism, individual statement formatters risk misplacing comments or duplicating boundary inspection logic.

## Decision

- **R-8D01DBCE-001** MAY: Formatter implementations MAY delegate inner comment layout to sub-suite formatters only after leading alternate branch comments have been partitioned and bound to the branch header.

## Policy Block

In scope:

- Formatting implementations for compound statements featuring alternate branches.
- Syntax tree transformations handling comment placement across multi-clause control structures.

Out of scope:

- Single-suite statement formatting without alternate branches.
- Expression-level formatting operations that do not manage clause headers.

## Rationale

- Using crate::comments::leading_alternate_branch_comments guarantees uniform comment attribution across branching constructs.
- Centralizing comment boundary partitioning avoids divergent ad-hoc slicing logic across individual statement formatting units.
- Explicit separation between trailing block comments and leading branch comments prevents formatting regressions when refactoring control flow branches.

## Consequences

Positive:

- Standardizes comment placement across compound branching statements.
- Prevents comments from being misassigned to preceding suite trailing tokens or swallowed by subsequent clauses.
- Eliminates duplicate comment boundary scanning logic across statement formatting units.

Negative:

- Couples statement formatters directly to the internal comments module API.
- Requires statement visitors to sequence comment emission strictly around branch keyword tokens.

## Alternatives

- Ad-hoc manual comment slicing within individual statement formatters (rejected)
  Rejected because: Duplicating comment boundary extraction across statement formatters leads to inconsistent comment placement and drift in formatting semantics.
  When valid: Valid only in isolated prototype parsers lacking shared formatting utilities.
- Treating alternate branch comments as trailing comments of preceding suites (rejected)
  Rejected because: Associating branch comments with preceding suites causes semantic misattribution when branches are relocated or refactored.
  When valid: Valid in line-based formatters without syntax-aware branch nodes.

## Risks

- Inconsistent range boundaries when source comments overlap with preceding suite trailing tokens.
  Mitigation: Enforce strict comment partitioning through shared range validation in the comments module.
  Owner: Engineering Team
- Performance overhead from scanning comment buffers repeatedly across multiple branches.
  Mitigation: Maintain an indexed comment buffer cursor passed sequentially through branch visitors.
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
- Callers formatting alternate branches isolate comments positioned before the branch keyword by invoking the comment partitioning utility before emitting the branch header token.
- Trailing comments from preceding child suites must be delineated so that alternate branch comments are strictly partitioned from previous suite boundaries.

## Continuation Context

Verify commands:

- Discover and execute the project test runner across syntax formatter test suites covering compound branch statements.
- Discover and execute the repository format verification script to confirm comment placement adheres to formatting snapshots.

Accept when:

- All statement formatter test suites covering compound multi-branch statements pass without regressions.
- Alternate branch comments remain positioned immediately prior to branch headers across automated test snapshots.

## Enforcement

- Verified by: Automated continuous integration test suites executing formatter regression suites.
- Verified by: Peer code review verifying compound statement formatting delegates branch comment handling to the designated utility.
- Violation handling: Pull requests exhibiting misplaced branch comments or manual comment slicing will be blocked until refactored to use the central utility.
- Exception process: Exceptions require approval from core formatting maintainers documented in an architecture review issue.
