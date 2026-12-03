---
version: 2
name: a27640ec-0adc-4358-baaa-49a05fd185d2-adoption-of-insta-for-snapshot-testing-of-formatted-outputs-and-syntax-directives-consumer-locate-repository-dependency-manifest-lock
description: "Adoption of insta for Snapshot Testing of Formatted Outputs and Syntax Directives: Consumer Locate Repository Dependency Manifest Lock"
metadata:
  actual:
    adr_id: a27640ec-0adc-4358-baaa-49a05fd185d2
    status: accepted
    candidate_group_id: 21c9b07a-5fed-4f9e-a26a-2561e7b2bc8a
    evidence:
      source: deep
  scope:
    root: crates/ruff_linter
    paths:
      - src/**
---

# Adoption of insta for Snapshot Testing of Formatted Outputs and Syntax Directives: Consumer Locate Repository Dependency Manifest Lock

Date: 2025-05-18
Deciders: Detection Pipeline (automated)

## Scope Paths

Root: `crates/ruff_linter`

Applies to:
- `src/**`

## Context

- Testing diagnostic emitters and source lexers requires asserting multi-line formatted output, token ranges, and complex parsed structures.
- Manual assertions for granular struct fields and exact string layouts create brittle, high-overhead test suites that discourage thorough regression coverage.
- Multiple test modules within the repository require a standardized harness to verify structured outputs with reproducible verification.

## Problem Statement

Validating complex diagnostic emitter outputs, lexer token streams, and source comment directives using manual assertions results in excessive boilerplate and brittle tests that obscure structural regressions. The codebase requires a consistent snapshot testing convention that accurately captures complex text and data structures while maintaining concise, verifiable test definitions.

## Decision

- **R-A27640EC-001** MUST: The consumer MUST locate the repository dependency manifest and lock artifact to resolve the exact locked version of the snapshot testing library before implementation.

## Policy Block

In scope:

- Unit and integration test suites validating diagnostic emitters, message formatting, syntax trivia, and lexer directive structures.
- Test scenarios involving multi-line terminal outputs or structured diagnostic outputs with source ranges.

Out of scope:

- Performance benchmarks and micro-benchmarking suites.
- Property-based testing suites where inputs and outputs are dynamically randomized and unsuitable for static snapshot baselines.

Exceptions:

- **EXC-39-001** The test targets trivial primitive values or scalar results where equality comparison is self-documenting.
  Approval: Team peer review during regular code review process.
  Documentation: Inline test comments explaining the preference for standard assertions over snapshots.

## Rationale

- Snapshot testing isolates visual formatting regressions in diagnostic output without requiring manual maintenance of dozens of individual string field assertions.
- The use of debug snapshots for structured parsing outputs ensures changes to token boundaries, spans, and error conditions are surfaced clearly in diffs.
- Inline snapshot support enables colocation of expected parsed values with input source snippets, improving test readability and review velocity.

## Consequences

Positive:

- Drastically reduces boilerplate code needed to test multi-line formatted strings, diagnostics, and token lexer outputs.
- Generates clear visual diffs when regressions or formatting adjustments occur.
- Supports both inline snapshots for concise localized testing and external snapshots for comprehensive diagnostic outputs.

Negative:

- Risk of developers blindly accepting updated snapshots without scrutinizing semantic regressions.
- Snapshot artifacts expand repository data footprint and can create merge contention during parallel refactoring.
- Refactoring display layouts or token representations can trigger widespread snapshot regeneration across test suites.

## Alternatives

- Manual equality assertions using standard equality check macros (rejected)
  Rejected because: Manual equality assertions for large diagnostics and structured AST tokens require high boilerplate, are difficult to read, and degrade maintainability when message formats change.
  When valid: Valid for simple scalar values, boolean conditions, or small structs where snapshot overhead is unwarranted.
- Custom golden-file fixture testing without a snapshot harness (rejected)
  Rejected because: Hand-rolled file fixtures require separate file management, custom diff rendering, and manual update tooling that increases maintenance friction compared to an integrated snapshot library.
  When valid: Valid when test fixtures must be shared across independent runtimes or language ecosystems that cannot run internal library macros.

## Risks

- Silent regression propagation through unexamined automatic snapshot updates.
  Mitigation: Mandate comprehensive review of snapshot diffs in continuous integration and code review workflows to prevent unintended output drifts.
  Owner: Engineering Team
- High repository churn and merge conflicts when large shared snapshot baselines change.
  Mitigation: Use inline snapshots for small structures and modularize snapshot scopes to minimize file bloat and cross-branch merge conflicts.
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
- When testing formatted text outputs, use string snapshot assertion macros to capture the complete emitted representation.
- When testing parsed tokens, comments, and lexer outputs, use debug snapshot assertion macros to capture the structured type representation.
- Prefer inline snapshot assertions for compact token and directive results to keep test fixtures directly adjacent to the input definitions.

## Continuation Context

Verify commands:

- Discover and execute the repository test runner targeting unit test suites with snapshot assertions enabled.
- Execute the repository snapshot review tool to verify that all snapshots match their expected baseline without outstanding changes.

Accept when:

- All snapshot tests execute and evaluate successfully against their registered snapshots during test execution.
- Snapshot changes resulting from structural or formatting updates are explicitly reviewed and checked into version control.
- No unresolved snapshot divergence errors or uncommitted snapshot artifacts remain in the test suite.

## Enforcement

- Verified by: Automated continuous integration test suites verifying that all snapshot assertions match saved snapshot states.
- Verified by: Peer code reviews verifying that snapshot changes represent intentional modifications rather than regressions.
- Violation handling: Continuous integration builds fail when snapshot mismatches or pending snapshot updates are detected.
- Violation handling: Pull requests containing undocumented snapshot churn or unreviewed updates are blocked from merging.
- Exception process: Exceptions must be submitted via code review pull request with justification explaining why snapshot validation cannot represent the target test scenario.
- Exception process: Approval is required from the quality engineering review team before bypassing snapshot requirements for complex emitter outputs.
