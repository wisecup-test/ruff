---
version: 2
name: 896ae7de-1351-42e2-8b6b-c0d27cf8d429-insta-snapshot-testing-for-unit-test-verification-consumers-inspect-repository-lock-resolution-artifact
description: "Insta Snapshot Testing for Unit Test Verification: Consumers Inspect Repository Lock Resolution Artifact"
metadata:
  actual:
    adr_id: 896ae7de-1351-42e2-8b6b-c0d27cf8d429
    status: accepted
    candidate_group_id: 979171dc-aea8-409d-b5be-c4abdd17330d
    evidence:
      source: deep
  scope:
    root: crates/ruff_python_parser
    paths:
      - src/**
---

# Insta Snapshot Testing for Unit Test Verification: Consumers Inspect Repository Lock Resolution Artifact

Date: 2025-05-18
Deciders: Detection Pipeline (automated)

## Scope Paths

Root: `crates/ruff_python_parser`

Applies to:
- `src/**`

## Context

- Lexer and parser subsystems produce complex, deeply nested structures including token sequences, abstract syntax trees, and rich diagnostic error objects.
- Writing manual assertions for every field across deeply nested structures creates extensive test boilerplate and high maintenance overhead when internal representation schemas evolve.
- The codebase exhibits widespread adoption of snapshot testing across parser, string, and lexer test suites, standardizing regression verification through committed reference snapshots.

## Problem Statement

Manual property-by-property assertion of complex lexical tokens and syntax trees is labor-intensive, error-prone, and fragile when internal data structures undergo structural refinement. The engineering team requires a consistent, low-friction testing strategy that reliably detects subtle syntax regressions, token stream anomalies, and error reporting shifts across diverse grammar constructs without inflating test code with repetitive boilerplate.

## Decision

- **R-896AE7DE-001** MUST: Consumers MUST inspect the repository lock or resolution artifact to determine the exact resolved version of the snapshot testing library and confirm API availability against that exact version's documentation before implementing snapshot tests.

## Policy Block

In scope:

- Unit test suites verifying parser syntax trees, expressions, and token streams.
- Unit test suites verifying lexer output tokens, indentation tracking, and lexical diagnostics.
- Test cases requiring full structural verification of complex nested diagnostic error types.

Out of scope:

- Unit tests evaluating primitive operations, boolean predicates, or standalone numeric limits.
- Integration tests or end-to-end workflows where snapshot verification of entire subsystem states is brittle.

## Rationale

- The IR evidence demonstrates consistent usage of insta::assert_snapshot! and insta::assert_debug_snapshot! across multiple parser and lexer test suites, confirming a coordinated snapshot testing strategy.
- Snapshot testing enables comprehensive regression tracking across edge cases such as line terminators, multiline formatting, and malformed inputs with minimal assertion code.
- Retaining standard scalar assertions alongside snapshot testing ensures fast feedback for primitive invariants while reserving snapshots for complex multi-field structural contracts.

## Consequences

Positive:

- Substantially reduces test code verbosity by replacing manual field-by-field assertions with concise snapshot calls.
- Immediately surfaces unanticipated structural changes in token sequences, syntax trees, and error diagnostics across edge cases.
- Simplifies test authoring for edge cases involving multi-line structures, line terminators, and formatted strings.

Negative:

- Requires ongoing maintenance and intentional review of snapshot diffs during legitimate syntax tree or grammar schema migrations.
- Risks accidental acceptance of unintended output changes if developers update snapshots without rigorous diff review.
- Increases repository size over time as serialized snapshot files accumulate alongside test modules.

## Alternatives

- Manual property-level assertion testing without snapshot fixtures (rejected)
  Rejected because: Creating and maintaining extensive field-level assertions across deeply nested syntax trees introduces high maintenance friction and incomplete regression coverage.
  When valid: Valid only for isolated unit tests evaluating single scalar invariants or primitive arithmetic logic.
- Golden file testing using custom file-reading and string-comparison fixtures (rejected)
  Rejected because: Custom file comparison fixtures lack standardized snapshot review workflows, interactive update mechanisms, and inline snapshot capabilities provided by dedicated snapshot libraries.
  When valid: Valid in legacy environments where external library dependencies cannot be added to the test harness.

## Risks

- Developers blindly approving snapshot changes during bulk updates, permitting silent behavioral regressions into master branches.
  Mitigation: Enforce strict peer review of snapshot diffs in pull requests and require CI pipelines to fail whenever pending snapshot changes remain uncommitted.
  Owner: engineering team
- Non-deterministic snapshot content caused by volatile formatting, platform-specific line separators, or non-deterministic collection iteration.
  Mitigation: Normalize whitespace, line separators, and collection sorting within test fixture transformation helpers prior to snapshot recording.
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
- Construct test helper functions that encapsulate input parsing and return standard formatted representation wrappers to keep individual test declarations concise.
- Employ inline snapshot assertions for compact token or error outputs while directing verbose syntax tree suites into external snapshot files.

## Continuation Context

Verify commands:

- Discover the workspace dependency manifest and inspect the build tool to determine the designated unit test execution command.
- Execute the project test command with snapshot verification flags to ensure all generated outputs match accepted snapshot artifacts.

Accept when:

- All unit tests execute successfully with zero snapshot mismatches against committed snapshot references.
- No untracked, pending, or unreviewed snapshot artifacts remain in the working tree after running the test suite.

## Enforcement

- Verified by: Automated continuous integration checks executing the project test runner in strict snapshot verification mode.
- Verified by: Mandatory code review policies requiring inspectable diffs for any modified or newly added snapshot files.
- Violation handling: Pull request workflows fail immediately if snapshot assertions detect discrepancies against committed artifacts.
- Violation handling: Code review rejection occurs when snapshot diffs contain unverified regressions or platform-dependent output artifacts.
- Exception process: Exceptions for non-snapshot testing of complex structures require team review demonstrating that snapshot fixtures are unsuited to the specific output domain.
- Exception process: Temporary test skips or waivers must be documented with an issue link and approved by senior maintainers.
