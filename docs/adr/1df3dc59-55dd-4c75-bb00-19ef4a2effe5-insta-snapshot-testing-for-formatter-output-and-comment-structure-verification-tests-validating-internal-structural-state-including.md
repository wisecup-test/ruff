---
version: 2
name: 1df3dc59-55dd-4c75-bb00-19ef4a2effe5-insta-snapshot-testing-for-formatter-output-and-comment-structure-verification-tests-validating-internal-structural-state-including
description: "Insta Snapshot Testing for Formatter Output and Comment Structure Verification: Tests Validating Internal Structural State Including"
metadata:
  actual:
    adr_id: 1df3dc59-55dd-4c75-bb00-19ef4a2effe5
    status: accepted
    candidate_group_id: 4e1999c6-b3c2-4a21-aa9b-9c1ad8029ee7
    evidence:
      source: deep
  scope:
    root: crates/ruff_python_formatter
    paths:
      - src/**
---

# Insta Snapshot Testing for Formatter Output and Comment Structure Verification: Tests Validating Internal Structural State Including

Date: 2025-05-14
Deciders: Detection Pipeline (automated)

## Scope Paths

Root: `crates/ruff_python_formatter`

Applies to:
- `src/**`

## Context

- The code formatter produces complex multi-line text and maintains structured mappings between AST nodes and trivia comments.
- Testing formatting transformations and comment node attachments with inline string assertions requires verbose and fragile test fixture definitions.
- The test suites adopt insta snapshot macros across formatting and comment inspection modules to capture and verify output representations.

## Problem Statement

Validating code formatting output and comment placement involves voluminous multi-line text and intricate structural debug representations that are tedious, error-prone, and noisy to assert using manual equality checks.

## Decision

- **R-1DF3DC59-001** SHOULD: Tests validating internal structural state, including comment maps and AST attachments, SHOULD use assert_debug_snapshot! to verify debug data structures against stored reference baselines.

## Policy Block

In scope:

- Unit and integration test suites validating code formatting output, AST printing, or comment attachment structures.

Out of scope:

- Property-based fuzz tests, performance benchmarks, and trivial scalar assertions where snapshot comparisons are unnecessary.

## Rationale

- Snapshot testing with insta provides readable diffs and automated baseline updates for complex multi-line text transformations.
- The assert_debug_snapshot! macro enables direct assertion of internal debug structures without requiring manual serialization or verbose struct assertions.
- Centralizing test assertions around snapshot baselines ensures regression protection across syntax corner cases.

## Consequences

Positive:

- Eliminates repetitive manual boilerplate for creating multi-line expected output strings in test cases
- Produces clear visual diffs when formatting rules or comment placement logic change
- Enables comprehensive debugging inspection of internal syntax structures like comment maps and token positions

Negative:

- Snapshot files must be stored and tracked in version control, increasing repository file counts
- Careless updating of snapshot baselines can inadvertently accept visual or structural regressions without proper human inspection
- Developers must adopt dedicated snapshot review workflows when intentional formatting modifications occur

## Alternatives

- Inline manual string and debug struct assertion comparisons (rejected)
  Rejected because: Hardcoding large multi-line formatted strings and debug comment mappings creates brittle, unmaintainable test fixtures that obscure actual formatting diffs.
  When valid: Simple scalar or single-line assertions where full structural or layout diffs are unnecessary.
- Custom file-based golden file comparison harness (rejected)
  Rejected because: Developing and maintaining an in-house baseline file comparison utility duplicates mature snapshot testing capabilities and adds unnecessary maintenance overhead.
  When valid: Environments where external snapshot libraries cannot be integrated into the test runner.

## Risks

- Unintended formatting regressions may be blindly accepted during batch snapshot update operations.
  Mitigation: Mandate code review verification for any committed snapshot file changes to prevent approving regression diffs.
  Owner: engineering team
- Snapshot file growth may inflate repository size and clutter diff reviews.
  Mitigation: Keep individual snapshot inputs focused and modular to prevent massive, unreadable snapshot files.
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
- Structure tests by executing formatting or AST comment mapping passes and passing the resulting debug view or code string directly to snapshot macros.
- Ensure snapshot files are checked into repository revision control in synchronization with the corresponding test case additions.

## Continuation Context

Verify commands:

- Execute the repository test runner targeting the formatter test suite to verify snapshot assertions against recorded references.
- Run the repository verification directive to detect any uncommitted or mismatched snapshot files.

Accept when:

- All snapshot assertions execute cleanly against recorded snapshot references during test suite execution
- New formatting and comment handling test cases record verifiable snapshot baselines without manual assertion formatting errors
- Continuous integration verification completes without uncommitted snapshot drift or assertion failures

## Enforcement

- Verified by: Automated continuous integration test suites verifying that all snapshot assertions match baseline records
- Verified by: Code review verification ensuring that modified snapshots correspond to intended formatting behavior changes
- Violation handling: Automated builds fail immediately if snapshot tests detect unmatched output or pending snapshot updates
- Violation handling: Pull requests introducing unreviewed or unintended snapshot diffs are blocked from merging
- Exception process: Developers seeking an exemption from snapshot testing for specific complex fixtures must submit an architectural justification to the engineering team.
