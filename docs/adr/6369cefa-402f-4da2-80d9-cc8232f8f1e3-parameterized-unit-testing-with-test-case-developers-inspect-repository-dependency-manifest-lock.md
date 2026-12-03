---
version: 2
name: 6369cefa-402f-4da2-80d9-cc8232f8f1e3-parameterized-unit-testing-with-test-case-developers-inspect-repository-dependency-manifest-lock
description: "Parameterized Unit Testing with test_case: Developers Inspect Repository Dependency Manifest Lock"
metadata:
  actual:
    adr_id: 6369cefa-402f-4da2-80d9-cc8232f8f1e3
    status: accepted
    candidate_group_id: 5c9fb625-40a6-4caa-ad8a-fe73aedf18f1
    evidence:
      source: deep
  scope:
    root: crates/ruff_notebook
    paths:
      - src/**
---

# Parameterized Unit Testing with test_case: Developers Inspect Repository Dependency Manifest Lock

Date: 2025-05-18
Deciders: Detection Pipeline (automated)

## Scope Paths

Root: `crates/ruff_notebook`

Applies to:
- `src/**`

## Context

- Notebook parsing, cell categorization, and source indexing require validating diverse input formats, schema edge cases, and language indicators against deterministic expected outputs.
- Standard individual unit tests for each parameter combination introduce extensive boilerplate code and obscure differences between scenarios.
- Looping over input matrices inside a single test body fails on the first mismatch, masking information about subsequent test case variants.

## Problem Statement

Validating tabular parsing and categorization scenarios with repetitive standalone test functions creates maintenance friction, while evaluating them in loops masks secondary failures; an ergonomic, declarative mechanism is needed to parameterize test cases across input variants.

## Decision

- **R-6369CEFA-001** MUST: Developers MUST inspect the repository dependency manifest and lock artifact to resolve the exact locked version of the testing dependency before implementing parameterized tests.

## Policy Block

In scope:

- Unit test suites exercising multi-case parser validations, schema checks, and file classification logic.
- Deterministic functions that transform discrete inputs into predictable outputs across multiple variants.

Out of scope:

- Integration tests requiring multi-process choreography or asynchronous external services.
- Single-case unit tests with unique fixture setups or divergent failure modes.

## Rationale

- Code evidence demonstrates the use of test_case attributes across file identification and cell classification tests, validating tabular inputs in a single declarative signature.
- Attribute-driven parameterization generates distinct test records during test execution, preserving granular diagnostics without manual test function proliferation.
- Standardizing on declarative parameterized testing maintains a clear separation between test inputs, execution logic, and expected outcomes.

## Consequences

Positive:

- Eliminates repetitive test boilerplate by consolidating multi-scenario evaluations into single parameterized functions.
- Generates discrete, named test execution items for each parameter row, enabling pinpoint failure diagnostics.
- Improves test matrix readability by surfacing inputs and expected outcomes in tabular declarative format.

Negative:

- Expands compile-time macro evaluation overhead during test target compilation.
- Couples unit test suites to an external procedural macro crate dependency.
- Complex or dynamically generated test data structures can be unwieldy to express as static macro argument literals.

## Alternatives

- Hand-rolled loop assertions within a single unit test function (rejected)
  Rejected because: Loops abort on the first assertion failure, concealing subsequent failure cases and obscuring distinct parameter lineage in test reporting.
  When valid: Valid when evaluating dynamic collections of unknown size at runtime where static parameter matrix declaration is impossible.
- Separate individual test functions for each input variant (rejected)
  Rejected because: Produces widespread boilerplate duplication, high maintenance overhead, and inconsistent assertion logic across identical evaluation branches.
  When valid: Valid when test cases require distinct setup rituals, isolated mocks, or divergent lifecycle management.

## Risks

- Excessive test case rows may inflate compilation times and lengthen test runner durations.
  Mitigation: Keep parameterized matrices focused on core input-output equivalence partitions rather than combinatorial explosions.
  Owner: engineering team
- Overusing parameterized attributes for scenarios with divergent preconditions can lead to convoluted test function logic.
  Mitigation: Reserve parameterized tests for uniform functional shapes; factor divergent behaviors into dedicated standalone test functions.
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
- Structure parameterized test functions to accept input parameters and expected outcome values directly in the function signature.
- Group shared test fixture path helpers and disk reads outside individual test assertions to preserve concise test declarations.
- Ensure each parameter row represents an orthogonal, identifiable behavioral scenario or edge case.

## Continuation Context

Verify commands:

- Discover and execute the project test runner script to evaluate all unit tests across the workspace.
- Discover the project linter and compiler verification commands to validate macro expansion and type safety across test targets.

Accept when:

- All parameterized unit test suites pass completely without failure when executed by the project test runner.
- Every parameterized test variant compiles and generates distinct test cases reporting clear pass or fail status per parameter input.
- The dependency manifest and resolved lock artifact confirm consistent alignment with the declared version range.

## Enforcement

- Verified by: Automated continuous integration checks executing the project test suite.
- Verified by: Peer code review validating adherence to parameterized testing standards for multi-variant scenarios.
- Violation handling: Continuous integration pipeline rejection on test failures.
- Violation handling: Code review feedback requiring refactoring repetitive test functions into parameterized attribute declarations.
- Exception process: Submit an architecture exception request during pull request review documenting why declarative parameterized testing is unsuitable for the target test cases.
- Exception process: Secure approval from domain testing maintainers prior to merging unparameterized repetitive test functions.
