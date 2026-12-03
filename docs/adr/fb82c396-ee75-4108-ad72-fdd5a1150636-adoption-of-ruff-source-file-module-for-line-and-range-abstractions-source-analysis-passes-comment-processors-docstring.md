---
version: 2
name: fb82c396-ee75-4108-ad72-fdd5a1150636-adoption-of-ruff-source-file-module-for-line-and-range-abstractions-source-analysis-passes-comment-processors-docstring
description: "Adoption of ruff_source_file Module for Line and Range Abstractions: Source Analysis Passes Comment Processors Docstring"
metadata:
  actual:
    adr_id: fb82c396-ee75-4108-ad72-fdd5a1150636
    status: accepted
    candidate_group_id: ac23ee03-2a34-4113-8842-cf6349213775
    evidence:
      source: deep
  scope:
    root: crates/ruff_linter
    paths:
      - src/comments/**
      - src/docstrings/**
      - src/rules/pycodestyle/**
---

# Adoption of ruff_source_file Module for Line and Range Abstractions: Source Analysis Passes Comment Processors Docstring

Date: 2025-05-18
Deciders: Detection Pipeline (automated)

## Scope Paths

Root: `crates/ruff_linter`

Applies to:
- `src/comments/**`
- `src/docstrings/**`
- `src/rules/pycodestyle/**`

## Context

- Syntax analysis and lint rules require accurate line and column tracking to report diagnostic ranges and evaluate style constraints.
- Direct string manipulation and scattered newline counting across rules introduce bugs and performance degradation on large source files.
- A dedicated internal module provides optimized line range indexing structures and line abstractions that can be shared across all linter passes.

## Problem Statement

Linter rules, docstring extractors, and comment parsers need consistent and efficient access to source line boundaries and offset ranges. Without a shared abstraction, individual rules risk reimplementing newline scanning and offset arithmetic inconsistently, leading to performance bottlenecks and discrepancies in source diagnostic reporting.

## Decision

- **R-FB82C396-001** MUST: Source analysis passes, comment processors, docstring handlers, and lint rules MUST use the ruff_source_file internal module for source line indexing and text range calculations rather than implementing custom newline scanning or byte offset slicing.

## Policy Block

In scope:

- Linter rules that inspect line length, line numbers, or line boundaries
- Comment and docstring parsing passes that compute text ranges or line positions

Out of scope:

- Pure AST rules that operate exclusively on syntax node structure without requiring source line or offset positions

## Rationale

- Centralizing line indexing in ruff_source_file ensures consistent interpretation of newlines, line breaks, and offset boundaries across all linter components.
- Shared abstractions such as LineRanges and Line eliminate duplicate parsing code and allow performance optimizations to benefit the entire tool.
- Internal module adoption establishes clean architectural boundaries between core source text representation and lint rule inspection.

## Consequences

Positive:

- Consistent line and range calculations across comment handling, docstring extraction, and rule evaluation
- Reduced code duplication across linter rules
- Centralized performance optimization for line boundary lookups

Negative:

- Coupling of lint rule implementations to internal source file crate API contracts
- Requires developers to understand shared abstraction traits before writing new source-sensitive lint rules

## Alternatives

- Ad-hoc string splitting and newline index calculation per rule module (rejected)
  Rejected because: Duplicating string scanning across individual lint rules increases maintenance burden, risks inconsistent newline handling, and degrades parsing performance
  When valid: Single-file prototype utilities where external workspace dependencies cannot be linked
- External third-party text indexing and span management crate (rejected)
  Rejected because: An external crate introduces unneeded third-party dependency surface area and may not align with project-specific UTF-8 and AST representation requirements
  When valid: Projects lacking internal workspace crate infrastructure

## Risks

- Changes to line indexing structures within the shared source file module could break downstream lint rule implementations
  Mitigation: Enforce comprehensive snapshot testing and maintain stable trait interfaces for range queries
  Owner: Core engineering team
- Overhead of line index computation if invoked repeatedly without caching across multiple lint passes
  Mitigation: Encourage line range computation at the file parse boundary and share references across rules
  Owner: Performance and infrastructure team

## Implementation Notes

- DISCOVERY POLICY (MANDATORY): This ADR omits all tool names, file names, commands, package managers, and version numbers. The consumer MUST derive them from the project repository.

LOCK-VERSION GROUNDING (MANDATORY) — before writing code that uses a versioned library, execute in order:
1. Find the dependency manifest in the repo. It declares ranges, not installed versions.
2. Identify the build tool from the manifest.
3. Inspect the repository lock or resolution artifact to determine the exact resolved version. This artifact is authoritative; build-tool output only verifies the active environment matches it.
4. Look up the official documentation, changelog, or public API reference for that exact version. Do not use training-data recall — fetch or search the public internet for version-specific docs.
5. Confirm every API, class, or function you will call exists in that exact version's documentation before using it.
6. For version-sensitive behavior, re-run steps 3-5 per dependency at point of use.
- Consumers implementing rules that need line position data must discover the module path for source file abstractions through the project workspace structure and import LineRanges or Line directly.
- Snapshot tests should be utilized to validate line extraction and comment boundary calculations against reference fixtures.

## Continuation Context

Verify commands:

- Discover the workspace test execution directive from project repository metadata and run the test suite covering source file and lint rule modules.
- Discover the project static analysis and formatting directives to verify compliance across all modified modules.

Accept when:

- All unit and snapshot test suites covering source line ranges, comment extraction, and rule evaluation pass without regressions.
- All imports of line range and line representation structures resolve to the internal source file module without duplicate line indexing implementations.

## Enforcement

- Verified by: Continuous integration automated test suites
- Verified by: Peer code review for pull requests modifying lint rules or syntax extraction passes
- Violation handling: Rejection of pull requests that implement custom line-splitting or ad-hoc offset calculations
- Violation handling: Required refactoring to adopt shared source file module abstractions prior to merge
- Exception process: Exceptions require documented architectural approval demonstrating why existing line abstractions cannot meet specialized performance or tokenization requirements
