---
version: 2
name: 2b3a28b0-482f-47c7-8ca4-6d84a47e60f3-ruff-python-parser-module-adoption-for-python-source-parsing-before-introducing-modifying-code-that-interacts
description: "ruff_python_parser Module Adoption for Python Source Parsing: Before Introducing Modifying Code That Interacts"
metadata:
  actual:
    adr_id: 2b3a28b0-482f-47c7-8ca4-6d84a47e60f3
    status: accepted
    candidate_group_id: f6bce8d9-1b81-4322-b0ea-b045f5bf81b0
    evidence:
      source: deep
  scope:
    root: crates/ruff_linter
    paths:
      - src/rules/**
---

# ruff_python_parser Module Adoption for Python Source Parsing: Before Introducing Modifying Code That Interacts

Date: 2025-05-18
Deciders: Detection Pipeline (automated)

## Scope Paths

Root: `crates/ruff_linter`

Applies to:
- `src/rules/**`

## Context

- Static analysis and linting rules require robust decomposition of Python source code into abstract syntax trees and token representations.
- Multiple rule implementations and test fixtures in the linter workspace require direct access to parsed statement suites and token sequences.
- Standardizing on an internal parsing module prevents fragmented syntax handling and divergent AST representations across rule categories.

## Problem Statement

Linter rules, fixers, and test harnesses require consistent and performant conversion of Python source text into syntax tree structures and token sequences. Ad-hoc or fragmented parsing strategies across rule implementations introduce syntax compatibility drift, duplicate parsing logic, and inconsistent token representation.

## Decision

- **R-2B3A28B0-001** MUST: Before introducing or modifying code that interacts with the parser library, developers MUST inspect the repository dependency resolution artifact to verify the exact resolved version and ensure that all invoked parser structures match that authoritative definition.

## Policy Block

In scope:

- All rule implementations, AST visitors, autofix routines, and unit tests requiring parsed Python source code, AST suites, or token streams.

Out of scope:

- Text-only inspections and comment heuristics that do not require syntactic parsing or AST validation.

## Rationale

- Centralizing Python syntax parsing within ruff_python_parser ensures consistent AST representations, syntax error handling, and token offsets across all linting rules.
- Invoking parse_module across rule implementations and test helpers eliminates duplicate parsing code and ensures unit test harnesses accurately simulate runtime AST traversal.
- Maintaining a dedicated parser module enables isolated parser optimizations, spec conformance updates, and memory-efficient tokenization across the workspace.

## Consequences

Positive:

- Guarantees unified Python abstract syntax tree and token stream representation across lint rules, autofix passes, and unit tests.
- Simplifies unit test construction through standardized parse_module test helpers that yield AST suites directly.
- Enables centralized syntax conformance improvements and performance optimizations across the entire workspace.

Negative:

- Couples downstream rule implementations and unit test fixtures to the specific AST structures and API surface of ruff_python_parser.
- Breaking changes in internal parser data structures require synchronized refactoring across rule implementations and test fixtures.

## Alternatives

- Independent regex-based or manual source tokenization within individual rules (rejected)
  Rejected because: Manual scanning fails to handle nested language constructs accurately and creates significant maintenance divergence across rules.
  When valid: Lightweight syntactic checks where full AST generation is unnecessary and regex extraction suffices.
- Integration of external runtime language interpreters for AST extraction (rejected)
  Rejected because: External runtime interpreters introduce significant memory overhead, foreign environment dependencies, and unacceptable performance latency.
  When valid: Scenarios requiring dynamic runtime reflection outside static source inspection.

## Risks

- AST schema evolutions or parser API breaking changes may invalidate downstream rule checks and test suites.
  Mitigation: Enforce strict dependency resolution verification against repository resolution artifacts and maintain comprehensive unit test coverage across rule suites.
  Owner: engineering team
- Parsing invalid or complex Python syntax could cause performance bottlenecks or unexpected parse failures.
  Mitigation: Design parse_module with robust error handling and resilient parsing strategies that recover gracefully on malformed inputs.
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
- Rule unit test fixtures should construct reusable helper routines that call parse_module, assert on the resulting AST suite, and verify rule behaviors against representative code samples.
- When implementing fixes or rule evaluations that require token boundaries, callers should extract tokens directly from the parsed module representation rather than executing secondary tokenization passes.

## Continuation Context

Verify commands:

- Discover and execute the repository unit test suite configured in the project workspace manifest to validate parser integration and AST traversal tests.
- Discover and invoke the project linter and static verification harness to confirm compliance with workspace module dependency boundaries.

Accept when:

- All unit tests exercising parse_module and downstream rule evaluations complete with zero failures.
- Workspace dependency verification confirms all AST parsing logic routes exclusively through ruff_python_parser.

## Enforcement

- Verified by: Continuous integration test passes executing workspace unit tests and AST inspection suites.
- Verified by: Automated architecture boundary checks verifying that rule modules depend solely on the approved parser module for syntax trees.
- Violation handling: Pull requests introducing duplicate parsers or unapproved AST generation mechanisms will be blocked by continuous integration checks.
- Exception process: Exceptions require formal architectural review and approval by the engineering maintainers, documented in an amendment record.
