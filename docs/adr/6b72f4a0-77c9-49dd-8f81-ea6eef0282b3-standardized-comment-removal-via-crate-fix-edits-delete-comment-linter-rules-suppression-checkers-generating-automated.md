---
version: 2
name: 6b72f4a0-77c9-49dd-8f81-ea6eef0282b3-standardized-comment-removal-via-crate-fix-edits-delete-comment-linter-rules-suppression-checkers-generating-automated
description: "Standardized Comment Removal via crate::fix::edits::delete_comment: Linter Rules Suppression Checkers Generating Automated"
metadata:
  actual:
    adr_id: 6b72f4a0-77c9-49dd-8f81-ea6eef0282b3
    status: accepted
    candidate_group_id: 28a5dd6e-28fb-4b74-973d-031d1fe99bcb
    evidence:
      source: deep
  scope:
    root: crates/ruff_linter
    paths:
      - src/checkers/**
      - src/rules/ruff/rules/**
---

# Standardized Comment Removal via crate::fix::edits::delete_comment: Linter Rules Suppression Checkers Generating Automated

Date: 2025-05-18
Deciders: Detection Pipeline (automated)

## Scope Paths

Root: `crates/ruff_linter`

Applies to:
- `src/checkers/**`
- `src/rules/ruff/rules/**`

## Context

- Automated diagnostic fixes in linting engines frequently need to remove suppression comments or invalid configuration directives without corrupting adjacent code.
- Direct slice deletions often introduce syntax errors by leaving empty trailing lines, incorrect indentation, or missing newline delimiters.
- The engine contains a dedicated internal module providing the crate::fix::edits::delete_comment abstraction to centralize comment deletion semantics.

## Problem Statement

Comment removal in source code requires precise handling of preceding whitespace, line breaks, and trailing trivia to avoid leaving empty lines or corrupting syntax. When lint rules implement custom slice deletion logic independently, inconsistencies and syntax bugs emerge across diagnostic fixes.

## Decision

- **R-6B72F4A0-001** MUST: Linter rules and suppression checkers generating automated fixes that delete comment entities MUST use crate::fix::edits::delete_comment rather than performing manual source text range deletions.

## Policy Block

In scope:

- Automated diagnostic fix implementations that delete suppression comments
- Automated diagnostic fix implementations that delete invalid or obsolete directive comments
- Checker routines managing inline suppression comment lifecycles

Out of scope:

- Diagnostic fixes that replace or rewrite non-comment syntax nodes
- Diagnostic fixes that modify comment text in place without removing the comment entity
- Read-only linter passes that report diagnostics without automated fix generation

## Rationale

- Centralizing comment deletion in crate::fix::edits::delete_comment establishes a single source of truth for trivia and newline handling.
- Consistent adoption across checkers and diagnostic rules prevents syntax corruption regressions when automated fixes are applied.
- The abstraction decouples high-level rule detection logic from low-level source text manipulation details.

## Consequences

Positive:

- Guarantees uniform whitespace, trivia, and newline preservation across all comment removal operations.
- Eliminates redundant range-calculation logic across checker routines and individual lint rules.
- Simplifies lint rule maintenance by isolating text edit construction inside a dedicated utility.

Negative:

- Couples comment deletion fix implementations to the shared fix module interface.
- Modifications to the shared deletion logic risk introducing regressions across multiple lint rules simultaneously.

## Alternatives

- Ad-hoc comment deletion logic implemented independently within individual lint rules (rejected)
  Rejected because: Leads to divergent whitespace handling, duplicated trivia offset calculations, and frequent syntax corruption when deleting adjacent comments.
  When valid: Only valid in isolated prototypes lacking access to shared edit abstractions.
- Generic raw text range deletion without trivia and comment boundary awareness (rejected)
  Rejected because: Leaves dangling empty lines or corrupted indentation because raw slice replacement does not account for trivia boundaries.
  When valid: Valid when replacing self-contained expression nodes where trivia preservation is managed by an external formatter.

## Risks

- A regression in the centralized comment deletion function impacts all rules and checkers that generate comment removal fixes.
  Mitigation: Maintain comprehensive test coverage for comment deletion across diverse trivia configurations including standalone lines, trailing comments, and file boundaries.
  Owner: Engineering team

## Implementation Notes

- DISCOVERY POLICY (MANDATORY): This ADR omits all tool names, file names, commands, package managers, and version numbers. The consumer MUST derive them from the project repository.

LOCK-VERSION GROUNDING (MANDATORY) — before writing code that uses a versioned library, execute in order:
1. Find the dependency manifest in the repo. It declares ranges, not installed versions.
2. Identify the build tool from the manifest.
3. Inspect the repository lock or resolution artifact to determine the exact resolved version. This artifact is authoritative; build-tool output only verifies the active environment matches it.
4. Look up the official documentation, changelog, or public API reference for that exact version. Do not use training-data recall — fetch or search the public internet for version-specific docs.
5. Confirm every API, class, or function you will call exists in that exact version's documentation before using it.
6. For version-sensitive behavior, re-run steps 3-5 per dependency at point of use.
- Ensure the source locator and comment ranges trivia provider are properly initialized before invoking comment deletion routines.
- Verify edge cases involving first-line comments, inline trailing comments, and comments preceding indentation blocks through targeted test cases.

## Continuation Context

Verify commands:

- Discover and run the project test suite covering linter rule fix generation to verify comment removal behavior.
- Discover and run the repository linter and static verification checks to confirm compliance with fix edit conventions.

Accept when:

- All automated fixes deleting suppression or invalid directive comments generate edits through crate::fix::edits::delete_comment.
- Project test suites verify that comment deletion preserves surrounding whitespace and line break invariants without syntactic regressions.

## Enforcement

- Verified by: Automated continuous integration test suites asserting fix generation and trivia retention.
- Verified by: Static verification checks enforcing internal module usage conventions.
- Verified by: Peer review during pull requests affecting diagnostic fixes.
- Violation handling: Pull requests introducing manual comment range slicing will be blocked during automated review.
- Violation handling: Contributors will be directed to refactor the fix generation to utilize crate::fix::edits::delete_comment.
- Exception process: Submit an architectural exception request detailing why the centralized comment deletion utility cannot satisfy the rule requirements.
- Exception process: Obtain review and approval from core module maintainers prior to merging custom edit implementations.
