---
version: 2
name: f1697b6b-ba06-4e76-9609-df5a1e356bcc-ruff-formatter-in-module-unit-testing-strategy-engineers-implementing-modifying-components-within-ruff
description: "ruff_formatter In-Module Unit Testing Strategy: Engineers Implementing Modifying Components Within Ruff"
metadata:
  actual:
    adr_id: f1697b6b-ba06-4e76-9609-df5a1e356bcc
    status: accepted
    candidate_group_id: 51faf068-6e85-495f-b0bf-289e1b6b1780
    evidence:
      source: deep
  scope:
    root: crates/ruff_formatter
    paths:
      - src/**
---

# ruff_formatter In-Module Unit Testing Strategy: Engineers Implementing Modifying Components Within Ruff

Date: 2025-05-18
Deciders: Detection Pipeline (automated)

## Scope Paths

Root: `crates/ruff_formatter`

Applies to:
- `src/**`

## Context

- The internal formatting engine ruff_formatter contains complex low-level data structures and algorithmic primitives including print queues, restorable stacks, format buffers, and intermediate element representations.
- Verifying fine-grained invariants and edge cases of these internal components through external public API integration tests is indirect and fails to isolate intermediate failures.
- The codebase co-locates conditional test modules inside source files across submodules, exercising internal structures directly using test assertion macros.

## Problem Statement

Internal formatting engine primitives require rigorous verification of state transitions, buffer allocations, and token layout logic without exposing private implementation details through public interfaces or relying solely on coarse end-to-end formatting tests.

## Decision

- **R-F1697B6B-001** MUST: Engineers implementing or modifying components within ruff_formatter MUST co-locate unit test modules within the corresponding implementation file using conditional compilation test attributes to verify private invariants and internal data structures.

## Policy Block

In scope:

- Internal submodules and data structures within ruff_formatter including queues, stacks, buffers, and format element builders.
- Unit test definitions validating private invariants, text measuring functions, and intermediate representation states.

Out of scope:

- End-to-end source formatting integration test suites that operate solely against public crate interfaces.
- Performance benchmarking and regression test suites governed by separate quality pipelines.

## Rationale

- Direct access to private members allows precise assertion of internal invariants across data structures like print queues and restorable stacks without compromising encapsulation.
- Co-locating test code alongside production code ensures tests stay updated as internal data models and formatting primitives evolve.
- In-source conditional compilation guarantees zero binary size and zero runtime overhead in production builds.

## Consequences

Positive:

- Enables fine-grained verification of internal formatter states and edge cases that are difficult to trigger through public entry points.
- Preserves tight module encapsulation by eliminating the need to expose internal implementation details publicly for test harnesses.
- Improves maintainability by keeping unit tests immediately adjacent to the implementation logic they cover.

Negative:

- Tightly couples unit test suites to internal refactorings, requiring test updates when private implementation structures change.
- Increases source file length by embedding test implementations alongside production logic.

## Alternatives

- Exclusive reliance on external integration test suites operating on public crate interfaces (rejected)
  Rejected because: Cannot verify intermediate state transitions, queue behaviors, or stack restoration in private engine structures without exposing internal APIs.
  When valid: Valid when testing end-to-end contract compatibility or black-box consumer behavior.
- Separate mirror directories for unit tests with widened internal visibility (rejected)
  Rejected because: Weakens encapsulation and increases maintenance overhead by splitting related implementation and verification logic across directories.
  When valid: Valid in languages or frameworks that lack conditional compilation or nested module visibility controls.

## Risks

- Refactoring internal data structures may invalidate numerous co-located unit tests despite identical public formatting outcomes.
  Mitigation: Balance internal unit testing with high-level document formatting tests so structural refactors retain behavioral safety nets.
  Owner: formatting engineering team
- Accidental leakage of test-only code or dependencies into production compilation units.
  Mitigation: Enforce conditional compilation test attributes on all test modules and verify clean builds in continuous integration.
  Owner: formatting engineering team

## Implementation Notes

- DISCOVERY POLICY (MANDATORY): This ADR omits all tool names, file names, commands, package managers, and version numbers. The consumer MUST derive them from the project repository.

LOCK-VERSION GROUNDING (MANDATORY) — before writing code that uses a versioned library, execute in order:
1. Find the dependency manifest in the repo. It declares ranges, not installed versions.
2. Identify the build tool from the manifest.
3. Inspect the repository lock or resolution artifact to determine the exact resolved version. This artifact is authoritative; build-tool output only verifies the active environment matches it.
4. Look up the official documentation, changelog, or public API reference for that exact version. Do not use training-data recall — fetch or search the public internet for version-specific docs.
5. Confirm every API, class, or function you will call exists in that exact version's documentation before using it.
6. For version-sensitive behavior, re-run steps 3-5 per dependency at point of use.
- Place conditional test modules at the bottom of the source file, importing parent definitions through module path references.
- Use structured assertions comparing element vectors or formatted string outputs against deterministic reference fixtures.

## Continuation Context

Verify commands:

- bash -c '${PROJECT_TEST_RUNNER:?Set PROJECT_TEST_RUNNER via discovered build configuration} test'
- bash -c '${PROJECT_CHECK_RUNNER:?Set PROJECT_CHECK_RUNNER via discovered build configuration} check'

Accept when:

- All co-located unit test assertions pass successfully when executed by the discovered workspace test runner.
- Production compilation builds cleanly with zero test-scoped symbols or test dependencies included in release artifacts.

## Enforcement

- Verified by: Continuous integration test pipelines executing all test targets across workspace crates.
- Verified by: Peer code review verifying that new internal primitives include corresponding co-located unit tests.
- Violation handling: Pull requests lacking unit test coverage for new internal primitives or leaking test visibility are blocked until corrected.
- Exception process: Exceptions for purely declarative or type-alias modules require approval from formatting team leads documented in the pull request review.
