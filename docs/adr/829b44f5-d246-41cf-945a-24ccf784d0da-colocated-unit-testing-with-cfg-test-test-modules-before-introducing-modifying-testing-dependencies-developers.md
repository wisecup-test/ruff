---
version: 2
name: 829b44f5-d246-41cf-945a-24ccf784d0da-colocated-unit-testing-with-cfg-test-test-modules-before-introducing-modifying-testing-dependencies-developers
description: "Colocated Unit Testing with `#[cfg(test)]` Test Modules: Before Introducing Modifying Testing Dependencies Developers"
metadata:
  actual:
    adr_id: 829b44f5-d246-41cf-945a-24ccf784d0da
    status: accepted
    candidate_group_id: 8880943c-1cc0-468e-b70a-40822d0c6aa0
    evidence:
      source: deep
  scope:
    root: crates/ruff_python_formatter
    paths:
      - src/**
---

# Colocated Unit Testing with `#[cfg(test)]` Test Modules: Before Introducing Modifying Testing Dependencies Developers

Date: 2025-05-18
Deciders: Detection Pipeline (automated)

## Scope Paths

Root: `crates/ruff_python_formatter`

Applies to:
- `src/**`

## Context

- Source modules in the syntax formatting engine implement intricate AST traversals, comment trivia positioning, and string normalization algorithms with strict internal invariants.
- Validating these internal algorithms requires immediate access to private types and helper functions without exposing private implementation details across module boundaries.
- Conditional compilation attributes allow unit tests to reside within the same source files as production implementations while preventing test code from compiling into production release artifacts.
- Multiple submodules combine inline assertion checks with snapshot comparisons to verify structural fidelity across complex syntax tree fixtures.

## Problem Statement

Validating formatting, trivia handling, and string normalization logic requires testing granular private invariants and edge-case permutations. Exposing private internal structures to external integration test suites compromises module boundaries, while separating test files creates synchronization friction during frequent AST refactorings.

## Decision

- **R-829B44F5-001** MUST: Before introducing or modifying testing dependencies, developers MUST discover the dependency manifest and authoritative resolution lock artifact to confirm the exact resolved dependency versions.

## Policy Block

In scope:

- Source modules containing domain logic, syntax tree transformations, comment placement routines, and string normalization algorithms.
- Internal data structures and algorithms requiring invariant verification with direct private member access.

Out of scope:

- End-to-end integration tests that exercise the public command-line interface or multi-crate compiler pipelines.
- System-level benchmark suites measuring whole-program execution throughput.

## Rationale

- Colocated `#[cfg(test)]` submodules allow tests to inspect and verify private state, structures, and helper functions without degrading encapsulation.
- Conditional compilation ensures zero runtime cost and zero binary bloat in release builds because the test submodule is omitted entirely during non-test compilation.
- Colocating tests beside implementation units reduces friction during refactoring, ensuring that invariant tests are updated in lockstep with internal algorithm changes.

## Consequences

Positive:

- Direct access to private types and functions enables granular verification of private invariants and edge cases without compromising module encapsulation.
- Conditional compilation guarantees that testing harnesses, assertions, and mock structures have zero impact on production release binaries.
- Colocation reduces developer friction during refactoring by keeping internal algorithm changes synchronized with corresponding unit tests.

Negative:

- Individual source files increase in line length when extensive test suites are embedded alongside implementations.
- Colocated unit testing does not validate public API ergonomics from the perspective of an external consuming crate.
- Extensive inline snapshot data or verbose fixture declarations can increase cognitive overhead during source reading.

## Alternatives

- Separate external test directory for all unit tests (rejected)
  Rejected because: Requires exposing internal helper methods and data structures across public module boundaries, violating encapsulation principles.
  When valid: When verifying public interface behavior across crate boundaries without requiring inspection of private module invariants.
- Dedicated parallel test files placed in adjacent directories (rejected)
  Rejected because: Increases file count overhead and complicates visibility boundaries across compilation modules without tangible maintenance benefit.
  When valid: When language or build system conventions prohibit conditional compilation within the same source file.

## Risks

- Large inline test modules make source files harder to navigate during routine maintenance.
  Mitigation: Place test modules strictly at the end of the source file and extract reusable test helpers into dedicated test-support modules.
  Owner: engineering team
- Over-reliance on private invariant testing might miss integration defects across module boundaries.
  Mitigation: Complement colocated unit tests with integration suites that exercise the public interface.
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
- Place the `#[cfg(test)] mod tests` declaration at the bottom of the source unit, scoping test-only imports and helper structures inside the module block.
- Structure test fixtures using minimal synthetic inputs to exercise discrete parsing, formatting, and comment-attachment edge cases deterministically.

## Continuation Context

Verify commands:

- Discover the project build tool and execute the test runner suite to verify that all colocated test modules pass.
- Execute the project compiler in release mode to verify that `#[cfg(test)]` modules and test dependencies are excluded from production artifacts.

Accept when:

- All colocated unit tests pass without failure under the project test runner.
- Release compilation succeeds without compiling test-only dependencies or symbols into production artifacts.

## Enforcement

- Verified by: Continuous integration pipelines executing the discovered test suite on all pull requests.
- Verified by: Peer review confirming that new or altered private logic includes corresponding colocated unit test coverage.
- Violation handling: Pull requests lacking unit tests for new or modified internal invariants are rejected until tests are provided.
- Violation handling: Test assertion failures or release compilation warnings block integration into protected branches.
- Exception process: Exceptions must be submitted via pull request review and approved by module maintainers with documented justification.
