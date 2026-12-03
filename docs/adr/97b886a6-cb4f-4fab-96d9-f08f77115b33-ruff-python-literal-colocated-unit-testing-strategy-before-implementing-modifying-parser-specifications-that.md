---
version: 2
name: 97b886a6-cb4f-4fab-96d9-f08f77115b33-ruff-python-literal-colocated-unit-testing-strategy-before-implementing-modifying-parser-specifications-that
description: "ruff_python_literal Colocated Unit Testing Strategy: Before Implementing Modifying Parser Specifications That"
metadata:
  actual:
    adr_id: 97b886a6-cb4f-4fab-96d9-f08f77115b33
    status: accepted
    candidate_group_id: e2a07b50-fab2-485b-801f-78b7c986e222
    evidence:
      source: deep
  scope:
    root: crates/ruff_python_literal
    paths:
      - src/**
---

# ruff_python_literal Colocated Unit Testing Strategy: Before Implementing Modifying Parser Specifications That

Date: 2025-05-15
Deciders: Detection Pipeline (automated)

## Scope Paths

Root: `crates/ruff_python_literal`

Applies to:
- `src/**`

## Context

- Literal parsing modules within ruff_python_literal require precise adherence to string formatting specifications and structured error handling.
- Colocated unit testing allows fine-grained verification of internal parsing routines without exposing internal implementation details publicly.
- Grammar specification rules and error enumerations require immediate validation across positive and negative input permutations.

## Problem Statement

String and literal parsing implementations require high specification fidelity and granular validation across syntax edge cases without exposing private parser internals or incurring runtime overhead in release artifacts.

## Decision

- **R-97B886A6-001** MUST: Before implementing or modifying parser specifications that depend on external dependencies, the consumer MUST inspect the repository lock artifact to verify the exact resolved dependency versions.

## Policy Block

In scope:

- Parsing and formatting modules within ruff_python_literal handling string syntax and literal tokenization.
- Unit test suites validating syntax rules, format specifiers, and parser error variants.

Out of scope:

- Integration tests validating cross-crate compilation or end-to-end linting execution.
- Benchmark suites evaluating parser throughput and memory consumption.

## Rationale

- Colocating unit tests inside the same module provides access to internal parsing structures and private helper routines while compiling out during release builds.
- Syntax parsing for literal formatting requires granular validation across diverse edge cases, where structured error enums ensure parser failures provide precise diagnostic coordinates.
- In-module test definitions keep grammar specification rules synchronized with parsing logic, preventing regression when extending language syntax.

## Consequences

Positive:

- Rapid developer feedback when modifying format string parsing rules without running full workspace integration suites.
- Tight coupling between parser error definitions and verification suites ensures all failure branches remain covered.
- Conditional compilation prevents test definitions from increasing final production binary size.

Negative:

- Source file line counts increase due to comprehensive inline test suites colocated with parsing logic.
- Compilation times for test targets increase as parser test suites expand.

## Alternatives

- External integration test directories for parser verification (rejected)
  Rejected because: External test directories cannot access non-public parser types and helper routines without exposing internal module details through public interfaces
  When valid: When testing package-level public APIs and multi-crate orchestration workflows
- Golden file fixture testing for syntax inputs (rejected)
  Rejected because: External fixtures introduce file system IO overhead and decouple error variant verification from module source code
  When valid: When managing large corpus regression suites or testing complete compiler pipeline passes

## Risks

- Extensive test modules within implementation files can obscure core parsing algorithms and maintenance focus.
  Mitigation: Separate sub-parsers into focused modular units and group test cases cleanly beneath implementation logic.
  Owner: Engineering Team
- In-module unit tests might miss holistic syntax combinations tested only in real-world codebases.
  Mitigation: Complement colocated unit suites with workspace-level parser validation suites and corpus testing.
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
- Organize unit tests within dedicated test modules guarded by conditional compilation attributes, importing items from the enclosing module.
- Structure test assertions to compare parsed data structures against expected enum variants and inspect structured error types on invalid inputs.

## Continuation Context

Verify commands:

- Discover and run the project test execution command for the target literal parsing module.
- Execute the repository code quality verification script to ensure all parsing unit tests pass without warnings.

Accept when:

- All unit tests in the literal parsing module pass successfully.
- All syntax parsing error branches and valid format permutations return expected structured variants without unexpected failure.

## Enforcement

- Verified by: Automated continuous integration pipeline running the test suite on every pull request.
- Verified by: Peer code review verifying that new parsing logic is accompanied by colocated unit test assertions.
- Violation handling: Continuous integration failure blocking pull request merge if tests fail or test coverage for parser branches is omitted.
- Violation handling: Review request rejection when parser modifications lack corresponding unit test validation.
- Exception process: Architectural review sign-off documented in issue tracking system for experimental parser prototypes.
