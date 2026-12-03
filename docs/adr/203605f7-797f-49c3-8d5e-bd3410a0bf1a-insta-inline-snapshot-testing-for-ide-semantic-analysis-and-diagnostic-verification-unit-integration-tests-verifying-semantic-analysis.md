---
version: 2
name: 203605f7-797f-49c3-8d5e-bd3410a0bf1a-insta-inline-snapshot-testing-for-ide-semantic-analysis-and-diagnostic-verification-unit-integration-tests-verifying-semantic-analysis
description: "insta Inline Snapshot Testing for IDE Semantic Analysis and Diagnostic Verification: Unit Integration Tests Verifying Semantic Analysis"
metadata:
  actual:
    adr_id: 203605f7-797f-49c3-8d5e-bd3410a0bf1a
    status: accepted
    candidate_group_id: c75897d0-8264-48ae-ab56-a58fe38a67fd
    evidence:
      source: deep
  scope:
    root: crates/ty_ide
    paths:
      - src/**
---

# insta Inline Snapshot Testing for IDE Semantic Analysis and Diagnostic Verification: Unit Integration Tests Verifying Semantic Analysis

Date: 2025-05-15
Deciders: Detection Pipeline (automated)

## Scope Paths

Root: `crates/ty_ide`

Applies to:
- `src/**`

## Context

- IDE language service components require testing complex diagnostic annotations, code actions, syntax folding ranges, and reference resolution.
- Manual assertion of exact text ranges, multi-line diagnostic rendering, and line-column pointers is tedious, fragile, and difficult to review in pull requests.
- The test suites across language service features consistently employ snapshot testing to validate rendered semantic outputs against expected inline text representations.

## Problem Statement

Validating language server analysis features like reference searches, symbol renames, call hierarchies, and diagnostic visual representations requires asserting exact text positions, spans, and multi-line visual pointers. Manually constructing and maintaining assert statements for formatted diagnostic snippets is prone to errors, reduces test readability, and complicates regression reviews.

## Decision

- **R-203605F7-001** MUST: All unit and integration tests verifying semantic analysis queries, code action diffs, and formatted diagnostic visual outputs MUST use insta inline snapshot assertions via assert_snapshot! to validate rendered representations against collocated inline expectations.

## Policy Block

In scope:

- Unit and integration tests covering language server features, compiler diagnostics, and code actions.
- Tests validating multi-line formatted text outputs, span decorations, and code transformations.

Out of scope:

- Low-level algorithmic unit tests verifying pure boolean predicates or numeric calculations where scalar equality suffices.
- Performance benchmarks and stress test harnesses.

## Rationale

- The codebase demonstrates wide adoption of inline snapshot testing across IDE feature suites, establishing it as the standard verification strategy for semantic and diagnostic output.
- Inline snapshots provide immediate context for expected compiler diagnostic visualizations, reducing cognitive load during regression investigation and test authoring.
- Snapshot diffing makes behavioral changes explicit during code review by displaying visual modifications to compiler underlines and annotations directly in source diffs.

## Consequences

Positive:

- Colocates test inputs and human-readable visual representations of IDE diagnostics and cursor positions within single test functions.
- Simplifies visual verification of complex multi-line span highlights and secondary diagnostic annotations.
- Eliminates boilerplate assertion code for structural text transformations, code actions, and semantic refactorings.

Negative:

- Developers may inadvertently accept incorrect behavioral regressions by running automated snapshot update passes without diligent diff review.
- Formatting adjustments to diagnostic presentation layers can trigger widespread snapshot updates across unrelated feature tests.

## Alternatives

- Manual structural equality assertions on diagnostic objects and abstract syntax tree structures (rejected)
  Rejected because: Maintaining explicit line-column offsets, span ranges, and formatted multi-line diagnostic strings in manual assertions creates high maintenance friction and obscures regression visual diffs.
  When valid: Valid for simple scalar outputs or small unit tests where visual rendering is irrelevant.
- External file-based snapshot storage in companion test directories (rejected)
  Rejected because: Separating test code from snapshot outputs reduces legibility and increases navigation overhead during routine code reviews of IDE feature behavior.
  When valid: Valid when snapshot payloads exceed manageable inline length thresholds such as multi-megabyte compiler dumps.

## Risks

- Developers may blindly accept updated snapshots using automated review tools without verifying the underlying semantic correctness.
  Mitigation: Enforce strict code review standards prohibiting bulk snapshot updates without accompanying domain logic justification, and use automated checks to flag snapshot-only pull requests.
  Owner: Engineering Team
- Minor cosmetic adjustments in diagnostic formatters can cause widespread snapshot failures across large numbers of test cases.
  Mitigation: Normalize line endings and implement snapshot filters for transient environment variations such as dynamic paths or platform-dependent whitespace.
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
- Colocate source code fixtures and expected diagnostic output within the same test function to maintain self-documenting test cases.
- Utilize specialized test adapter types that format semantic analysis queries into consistent human-readable diagnostic layouts before invoking snapshot assertions.

## Continuation Context

Verify commands:

- Discover the workspace test runner from the repository configuration and execute the unit test suites covering language service features.
- Execute the project snapshot review command in verification mode to detect unresolved or mismatched snapshots across the workspace.

Accept when:

- All snapshot assertions match rendered diagnostic and semantic output without pending review discrepancies.
- Visual span annotations and diagnostic outputs in inline snapshots accurately reflect expected semantic analysis results.

## Enforcement

- Verified by: Automated integration test suites enforcing snapshot fidelity during continuous integration checks.
- Verified by: Peer code reviews verifying that snapshot diffs correspond directly to intentional semantic changes.
- Violation handling: Continuous integration builds fail when snapshot mismatches or unstaged snapshot modifications are detected.
- Violation handling: Pull requests introducing unreviewed snapshot churn or bypassing snapshot harnesses are rejected.
- Exception process: Exceptions permitting non-snapshot verification must be documented in test module headers and approved by testing leads during architectural review.
