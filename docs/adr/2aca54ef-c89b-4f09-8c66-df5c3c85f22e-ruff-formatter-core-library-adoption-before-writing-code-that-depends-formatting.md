---
version: 2
name: 2aca54ef-c89b-4f09-8c66-df5c3c85f22e-ruff-formatter-core-library-adoption-before-writing-code-that-depends-formatting
description: "ruff_formatter Core Library Adoption: Before Writing Code That Depends Formatting"
metadata:
  actual:
    adr_id: 2aca54ef-c89b-4f09-8c66-df5c3c85f22e
    status: accepted
    candidate_group_id: def3b91a-2be9-463d-89f3-aeccb0c0104b
    evidence:
      source: deep
  scope:
    root: crates/ruff_python_formatter
    paths:
      - src/expression/**
      - src/statement/**
---

# ruff_formatter Core Library Adoption: Before Writing Code That Depends Formatting

Date: 2025-02-18
Deciders: Detection Pipeline (automated)

## Scope Paths

Root: `crates/ruff_python_formatter`

Applies to:
- `src/expression/**`
- `src/statement/**`

## Context

- The code formatting engine requires a scalable, composable mechanism to transform diverse syntax tree structures into standardized textual representations.
- Formatting rules must handle intricate line-wrapping, indentation, and trivia placement across nested grammar elements while adhering to configurable formatting preferences.
- Multiple formatting modules implement shared traits and pipeline functions provided by the core formatting library to standardize AST formatting behavior.

## Problem Statement

Formatting syntax trees without a unified formatting library leads to fragmented formatting heuristics, inconsistent line-wrapping logic, and repetitive boilerplate for propagating formatting options across nested expressions and statement suites.

## Decision

- **R-2ACA54EF-001** MUST: Before writing code that depends on the formatting library, developers MUST inspect the repository lock or resolution artifact to determine the exact resolved dependency version and verify API availability against that exact version documentation.

## Policy Block

In scope:

- Formatting rule implementations for language grammar constructs such as expressions and statement suites.
- Formatting subsystem components integrating with the unified formatting engine pipeline.

Out of scope:

- Lexical analysis and raw tokenization components that do not emit formatted syntax structures.
- Syntax parsing routines operating upstream of the formatting pipeline.

## Rationale

- Adopting the dedicated formatting library standardizes syntax tree transformation into layout elements across all grammar elements.
- Intermediate representation evidence confirms multi-module adoption of FormatRuleWithOptions and format pipelines, demonstrating a consistent architectural foundation.
- Trait-driven formatting decouples grammar traversal rules from layout heuristics, reducing formatting bugs and edge-case divergence.

## Consequences

Positive:

- Consistent layout generation across diverse syntax tree node types with centralized line-wrapping and indentation logic.
- Decoupled formatting rules that can be independently unit tested with simulated formatting contexts.
- Uniform options propagation across statement suites and nested expressions.

Negative:

- Increased boilerplate required to define formatting traits and options structures for each syntax node type.
- Requires developers to understand intermediate formatting abstractions rather than emitting direct string outputs.

## Alternatives

- Direct ad-hoc string concatenation for syntax tree node formatting (rejected)
  Rejected because: Lacks structural composability, fails to support dynamic line breaking, and prevents uniform whitespace and indentation configuration propagation.
  When valid: Only viable for trivial syntax snippets without nested structure or line-wrapping constraints.
- Dedicated standalone formatting routines per syntax node without shared trait abstractions (rejected)
  Rejected because: Duplicates option propagation logic across syntax nodes and prevents unified invocation through standardized formatting engine pipelines.
  When valid: Viable in small monolithic formatters with a minimal, fixed grammar set.

## Risks

- Breaking API changes across formatting library revisions causing compile-time trait mismatches.
  Mitigation: Enforce strict lock-file version resolution and verify API contracts against exact version documentation prior to dependency updates.
  Owner: engineering team
- Steep learning curve for trait-based formatting abstractions compared to direct string generation.
  Mitigation: Provide internal reference implementations for common syntax node patterns such as expressions and suites to guide contributors.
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
- Structure formatting rules by separating context extraction from layout emission, leveraging formatting context objects to propagate configuration down the syntax tree hierarchy.
- Unit test suites should instantiate formatting context instances with explicit formatting options and verify printed output against normalized string expectations.

## Continuation Context

Verify commands:

- Discover the workspace build and test execution script from the repository manifest and run the test suite covering the formatting components.
- Execute the workspace linting and type verification scripts discovered from project metadata to validate trait implementations.

Accept when:

- All unit tests verifying expression and statement suite formatting pass without assertion failures.
- Compiler and lint checks confirm that all formatting rules implement the required formatting interfaces with exact type signatures.

## Enforcement

- Verified by: Automated continuous integration pipelines executing compiler checks and formatting test suites.
- Verified by: Peer review verifying compliance with formatting trait boundaries and options propagation conventions.
- Violation handling: Pull requests bypassing formatting library abstractions or implementing manual string formatting are blocked from merging.
- Violation handling: Existing violations discovered during audit must be refactored into standard formatting rules prior to subsequent releases.
- Exception process: Exceptions require formal justification submitted via an architectural exception issue and approval from formatting subsystem maintainers.
