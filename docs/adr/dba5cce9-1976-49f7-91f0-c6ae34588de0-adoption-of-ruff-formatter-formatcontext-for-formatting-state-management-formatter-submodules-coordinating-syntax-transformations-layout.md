---
version: 2
name: dba5cce9-1976-49f7-91f0-c6ae34588de0-adoption-of-ruff-formatter-formatcontext-for-formatting-state-management-formatter-submodules-coordinating-syntax-transformations-layout
description: "Adoption of ruff_formatter::FormatContext for Formatting State Management: Formatter Submodules Coordinating Syntax Transformations Layout"
metadata:
  actual:
    adr_id: dba5cce9-1976-49f7-91f0-c6ae34588de0
    status: accepted
    candidate_group_id: 51cd411d-3026-4b39-9165-8d5af95e4b8f
    evidence:
      source: deep
  scope:
    root: crates/ruff_python_formatter
    paths:
      - src/other/**
      - src/string/**
---

# Adoption of ruff_formatter::FormatContext for Formatting State Management: Formatter Submodules Coordinating Syntax Transformations Layout

Date: 2025-05-18
Deciders: Detection Pipeline (automated)

## Scope Paths

Root: `crates/ruff_python_formatter`

Applies to:
- `src/other/**`
- `src/string/**`

## Context

- Syntax formatting engines require a coherent mechanism to propagate layout options, comment positions, and indentation state across diverse language constructs.
- Formatting subroutines such as string normalization and comma placement independently require access to central formatting configuration and contextual rules.
- Decoupling domain-specific syntax traversal from core formatting machinery requires a standardized contextual interface across formatting submodules.

## Problem Statement

Syntax formatting subroutines across string normalization and punctuation handling require contextual formatting state such as indentation, comment attachment, and line configuration. Without a standardized context abstraction, individual formatting submodules risk diverging in configuration handling or duplicating context-tracking logic across AST handlers.

## Decision

- **R-DBA5CCE9-001** MUST: Formatter submodules coordinating syntax transformations and layout adjustments MUST accept and query ruff_formatter::FormatContext to obtain formatting options and engine state.

## Policy Block

In scope:

- Syntax formatting modules responsible for transforming, normalizing, or structuring language elements
- Subroutines that query layout configuration, comment placement, or formatting state

Out of scope:

- Independent text utility routines operating without syntax context or layout configuration
- Pure abstract syntax tree data definitions and traversal visitors that do not emit formatted text

## Rationale

- Codebase evidence demonstrates consistent adoption of ruff_formatter::FormatContext across distinct formatting units including string normalization and comma handling.
- Employing a shared context structure ensures that user formatting preferences and layout options are uniformly respected across all syntax formatting rules.
- Passing context references avoids redundant memory allocations during syntax tree layout evaluation and preserves configuration immutability.

## Consequences

Positive:

- Uniform propagation of formatting options, comment positions, and layout constraints across all syntax formatting modules.
- Prevention of divergent configuration handling and redundant state management logic across distinct formatting subroutines.
- Efficient context sharing via borrowed references without allocating redundant intermediate configuration structures.

Negative:

- Formatter submodules are coupled to the interface and lifecycle of the central formatting context abstraction.
- Mocking or constructing context structures for fine-grained isolated unit tests introduces additional test fixture overhead.

## Alternatives

- Passing individual layout parameters and configuration flags as discrete arguments to each formatting function (rejected)
  Rejected because: Expanding argument lists causes signature instability across syntax handlers and complicates propagating newly introduced formatting options.
  When valid: Valid only in isolated utility routines that transform text without reference to layout or formatting context.
- Storing formatting state in global thread-local or process-level configuration singletons (rejected)
  Rejected because: Global state impairs concurrent formatting workflows, prevents parallel testing, and hinders formatting tasks that require localized configuration adjustments.
  When valid: Valid in single-threaded command-line utilities with strictly uniform process-wide formatting behavior.

## Risks

- Coupling syntax-specific formatting modules to changes in the core formatting engine context interface.
  Mitigation: Expose narrow trait-based interfaces and immutable accessors rather than exposing mutable internals.
  Owner: engineering team
- Performance overhead if context queries trigger redundant computations during high-frequency syntax traversal.
  Mitigation: Cache computed layout metrics within the context or pass precalculated metrics where practical.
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
- Formatting subroutines should accept borrowed references to the context to ensure zero-cost propagation across nested syntax elements.
- Extraction of configuration values from the format context should occur at subroutine entry to promote modularity and testability.

## Continuation Context

Verify commands:

- Discover and execute the project test runner for syntax formatting modules.
- Discover and execute the repository static analysis and linting scripts to verify compliance with context conventions.

Accept when:

- All syntax formatting test suites execute successfully with format context integration.
- Repository verification and static analysis checks pass with zero violations.

## Enforcement

- Verified by: Automated test suites executed during continuous integration covering formatting modules
- Verified by: Peer code review mandatory for changes modifying syntax formatting or layout routines
- Violation handling: Pull requests introducing uncoordinated formatting state or bypassing the shared format context are blocked during code review
- Violation handling: Automated test failures in formatting verification reject the proposed changes
- Exception process: Exceptions require documented architectural review demonstrating that the routine operates independently of formatting layout state and configuration.
