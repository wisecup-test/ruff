---
version: 2
name: f8ca9404-68e9-46ae-9879-6fb6ac9b24c2-adoption-of-insta-snapshot-testing-with-cursor-fixtures-for-ide-feature-verification-unit-tests-language-server-queries-navigation
description: "Adoption of insta Snapshot Testing with Cursor Fixtures for IDE Feature Verification: Unit Tests Language Server Queries Navigation"
metadata:
  actual:
    adr_id: f8ca9404-68e9-46ae-9879-6fb6ac9b24c2
    status: accepted
    candidate_group_id: 80d9b532-6016-439f-993c-e891f3f29a84
    evidence:
      source: deep
  scope:
    root: crates/ty_ide
    paths:
      - src/**
---

# Adoption of insta Snapshot Testing with Cursor Fixtures for IDE Feature Verification: Unit Tests Language Server Queries Navigation

Date: 2025-05-18
Deciders: Detection Pipeline (automated)

## Scope Paths

Root: `crates/ty_ide`

Applies to:
- `src/**`

## Context

- Language server queries and IDE semantic features produce complex multi-location spans, range mappings, and diagnostic annotations across multiple source files.
- Traditional imperative assertions on internal coordinates and hierarchical data structures introduce significant boilerplate and make test assertions brittle to incidental structure updates.
- A consistent testing harness utilizing cursor-driven source snippets and snapshot comparisons ensures high regression fidelity across diverse language constructs and syntax forms.

## Problem Statement

Verifying language analysis capabilities, symbol resolution, and IDE actions requires evaluating complex combinations of file locations, token ranges, code replacement diffs, and hierarchy trees. Handcrafting structural assertions against deeply nested abstract syntax representations is error-prone, obscures regression details during test failures, and slows down feature development. A standardized, readable, and visual testing strategy is required to capture semantic expectations concisely.

## Decision

- **R-F8CA9404-001** MUST: Unit tests for language server queries, navigation features, and semantic code actions MUST use snapshot assertions via assert_snapshot! combined with cursor-delimited test fixtures to verify output correctness.

## Policy Block

In scope:

- Unit test modules for IDE language features, semantic analysis queries, and code actions that operate on source code coordinates and span ranges.
- Test suites verifying compiler and semantic model diagnostic outputs, completions, renames, and call hierarchies.

Out of scope:

- Performance benchmarks and throughput profiling suites.
- Low-level primitive utility tests that validate deterministic mathematical or scalar conversions without source text references.

## Rationale

- Snapshot testing captures the complete formatted representation of diagnostic output and source span annotations, making regressions visually apparent during automated validation.
- Cursor test harnesses allow defining mock single-file and multi-file scenarios inline with explicit cursor placement markers, making test intent readable and self-contained.
- Enforcing diagnostic rendering abstractions decouples query verification from underlying compiler database memory layouts and internal representation mutations.

## Consequences

Positive:

- Provides immediate visual clarity and readable inline diffs for complex source range annotations and multi-file query results.
- Reduces test authoring friction by automating fixture generation through cursor-driven source harness expansion.
- Preserves rich diagnostic representation including severity levels, secondary span labels, and fix diffs directly within test declarations.

Negative:

- Snapshot churn requires deliberate review to distinguish intentional output evolutions from unintended regressions.
- Inline snapshot strings increase the source line count within test modules across feature suites.
- Nondeterministic ordering in query outputs causes spurious snapshot failures unless explicit sorting keys are enforced before rendering.

## Alternatives

- Manual structural assertions on abstract syntax tree nodes and position structures (rejected)
  Rejected because: Asserting individual coordinate offsets, spans, and nested collection structures requires hundreds of lines of boilerplate per test case and fails to reveal human-readable visual diffs when regressions occur.
  When valid: Valid only for low-level primitive unit tests asserting single integer arithmetic or boolean predicate flags.
- External snapshot file storage per test case (rejected)
  Rejected because: Decoupling snapshot expectations into distinct filesystem directories obscures immediate readability of test inputs and expected outputs within test suites.
  When valid: Valid when output payloads exceed thousands of lines or represent binary asset outputs.

## Risks

- Blindly updating snapshot expectations without verifying semantic correctness can mask subtle regressions in query resolution.
  Mitigation: Enforce rigorous code review on all snapshot diffs in pull requests and require automated CI checks that forbid automatic snapshot acceptance during builds.
  Owner: engineering team
- Platform-specific line terminators or path formatting differences could cause spurious test failures across developer environments.
  Mitigation: Normalize or filter platform-specific file system paths and non-deterministic line endings before snapshot comparison.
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
- Construct cursor test fixtures using standard delimiter markers within mock source strings to specify precise invocation offsets without calculating absolute character indices manually.
- Render query outputs through diagnostic conversion traits to format multi-span call hierarchies, rename targets, and reference locations consistently across test modules.
- Sort multi-target collections deterministically by file identification and span offset prior to rendering diagnostic snapshot strings.

## Continuation Context

Verify commands:

- Discover the project test runner configuration and execute all unit tests in snapshot verification mode.
- Discover the workspace linting and formatting configuration to ensure test modules conform to established code styling rules.

Accept when:

- All automated test suites executing snapshot assertions complete with zero snapshot mismatches across all test modules.
- New language server and IDE feature unit tests implement cursor fixture harnesses and inline snapshot verifications for all supported language constructs.
- Diagnostic formatting renders clear primary and secondary span annotations within all snapshot assertions without hardcoded file system paths.

## Enforcement

- Verified by: Automated continuous integration pipeline executing the repository test runner in strict snapshot verification mode.
- Verified by: Peer code reviews verifying cursor harness usage and reviewing snapshot diff validity.
- Violation handling: Pull requests introducing unreviewed snapshot updates or failing snapshot assertions are automatically blocked by continuous integration.
- Violation handling: Test modules omitting cursor harnesses for position-dependent queries must be revised before merge approval.
- Exception process: Deviations from snapshot verification require formal architecture review and documentation detailing why structural assertion is necessary.
- Exception process: Temporary exemptions must specify an expiration milestone and issue tracking ticket.
