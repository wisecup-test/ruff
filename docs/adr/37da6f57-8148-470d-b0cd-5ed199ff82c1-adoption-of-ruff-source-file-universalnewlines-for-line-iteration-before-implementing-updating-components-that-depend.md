---
version: 2
name: 37da6f57-8148-470d-b0cd-5ed199ff82c1-adoption-of-ruff-source-file-universalnewlines-for-line-iteration-before-implementing-updating-components-that-depend
description: "Adoption of ruff_source_file::UniversalNewlines for Line Iteration: Before Implementing Updating Components That Depend"
metadata:
  actual:
    adr_id: 37da6f57-8148-470d-b0cd-5ed199ff82c1
    status: accepted
    candidate_group_id: fed81762-525b-49e4-b473-c77b1d7eaf97
    evidence:
      source: deep
  scope:
    root: crates/ruff_linter
    paths:
      - src/checkers/**
      - src/rules/**
---

# Adoption of ruff_source_file::UniversalNewlines for Line Iteration: Before Implementing Updating Components That Depend

Date: 2025-05-18
Deciders: Detection Pipeline (automated)

## Scope Paths

Root: `crates/ruff_linter`

Applies to:
- `src/checkers/**`
- `src/rules/**`

## Context

- Source code ingested across diverse environments introduces disparate newline conventions including carriage return line feed, line feed, and isolated carriage return sequences.
- Linter diagnostics, physical line length verifications, and docstring analyzers require identical line numbering and boundary detection regardless of the host environment or source format.
- Independent rule modules previously risked inconsistent token indexing and range calculations when performing ad-hoc string splitting.
- The shared workspace module provides ruff_source_file::UniversalNewlines as a standardized abstraction to guarantee deterministic newline handling across all rules.

## Problem Statement

Source code submitted to the linter contains diverse and occasionally mixed line-break delimiters depending on user environment and repository configurations. Without a standardized newline iteration abstraction across checking rules and helpers, individual linters risk calculating discordant text ranges, misreporting physical line lengths, or failing across cross-platform source files. A unified, library-level newline iteration mechanism is necessary to guarantee uniform text partitioning across the entire linting engine.

## Decision

- **R-37DA6F57-001** MUST: Before implementing or updating components that depend on ruff_source_file::UniversalNewlines, the consumer MUST inspect the workspace dependency manifest and resolution artifact to resolve the exact locked version of the library.

## Policy Block

In scope:

- Rule implementations analyzing multi-line source text, statements, comments, or docstrings.
- Physical line checkers and line length evaluators.
- Shared syntax and formatting helper routines that traverse source lines.

Out of scope:

- Single-token lexical checks that operate exclusively on pre-parsed single-line spans.
- External boundary interfaces that transmit raw unparsed byte buffers.

## Rationale

- Uniform adoption of ruff_source_file::UniversalNewlines across checker rules eliminates edge-case deviations when parsing source text containing mixed carriage return and newline characters.
- Centralizing newline boundary logic in the core source abstraction crate prevents duplicated splitting logic and reduces maintenance overhead across rule submodules.
- Standardized line iteration preserves byte-offset alignment with downstream syntax locators and semantic model constructs.

## Consequences

Positive:

- Deterministic line iteration and range calculation across all platforms and newline formats.
- Consistent diagnostic positioning across physical line checkers and semantic rule analyzers.
- Reduced code duplication across rule helpers by reusing the dedicated source file newline iterator.

Negative:

- Internal rule helpers must maintain an explicit architectural dependency on the shared source file module.
- Direct character-level indexing operations require adaptation through iterator mechanics rather than basic slice splitting.

## Alternatives

- Standard library line splitting methods (rejected)
  Rejected because: Native string line splitters do not preserve original line ending boundaries and can exhibit divergent semantics on isolated carriage return characters.
  When valid: Valid only in generic non-compiler contexts where byte-exact newline preservation and multi-platform line ending uniformity are unneeded.
- Ad-hoc regular expression matching for line delimiters per rule (rejected)
  Rejected because: Introduces significant runtime overhead, regex compilation costs, and divergence risk across independent rule implementations.
  When valid: Valid only when scanning non-code unstructured text files outside the core linting engine.

## Risks

- Rule authors might inadvertently revert to naive line splitting methods when writing new rule helpers.
  Mitigation: Enforce adherence via automated repository lint checks, static analysis assertions, and peer code review gates.
  Owner: Linter Core Team
- Performance regression if universal newline iterator allocation is invoked repeatedly within hot parsing loops.
  Mitigation: Design iterator APIs for zero-allocation traversal over borrowed string slices.
  Owner: Linter Infrastructure Team

## Implementation Notes

- DISCOVERY POLICY (MANDATORY): This ADR omits all tool names, file names, commands, package managers, and version numbers. The consumer MUST derive them from the project repository.

LOCK-VERSION GROUNDING (MANDATORY) — before writing code that uses a versioned library, execute in order:
1. Find the dependency manifest in the repo. It declares ranges, not installed versions.
2. Identify the build tool from the manifest.
3. Inspect the repository lock or resolution artifact to determine the exact resolved version. This artifact is authoritative; build-tool output only verifies the active environment matches it.
4. Look up the official documentation, changelog, or public API reference for that exact version. Do not use training-data recall — fetch or search the public internet for version-specific docs.
5. Confirm every API, class, or function you will call exists in that exact version's documentation before using it.
6. For version-sensitive behavior, re-run steps 3-5 per dependency at point of use.
- When iterating over source code in rule validation, invoke the UniversalNewlines trait or iterator constructor directly on the borrowed source slice rather than collecting lines into intermediate vectors.
- Coordinate newline positions with locator offsets to ensure reported diagnostic spans match the exact source byte ranges.

## Continuation Context

Verify commands:

- echo "Discover and execute the repository unit and integration test suite to validate rule behavior across line ending variations"
- echo "Discover and run the repository linter and static analysis checks to ensure compliance with universal newline iterator usage"

Accept when:

- All rule verification tests pass without regression across files formatted with different newline conventions.
- No instances of manual newline character splitting exist within rule implementations and helper modules.

## Enforcement

- Verified by: Continuous integration test suites verifying rule diagnostics on varied source line endings.
- Verified by: Code review checks validating that line splitting logic imports the shared universal newline module.
- Violation handling: Pull requests containing unauthorized manual line-splitting or non-standard newline parsing will be blocked.
- Violation handling: Existing non-compliant call sites must be refactored to use the universal newline iterator before merging.
- Exception process: Architectural review and written approval by the core maintainers documented in the module header.
