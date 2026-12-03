---
version: 2
name: 420e4e2a-87a5-4c06-bc2c-99f713c97645-ranged-start-offset-accessor-pattern-for-syntax-location-derivation-codebase-restrict-invocations-start-offset-methods
description: "Ranged Start Offset Accessor Pattern for Syntax Location Derivation: Codebase Restrict Invocations Start Offset Methods"
metadata:
  actual:
    adr_id: 420e4e2a-87a5-4c06-bc2c-99f713c97645
    status: accepted
    candidate_group_id: b32536f5-47c5-43f9-b148-5e93bda64df6
    evidence:
      source: deep
  scope:
    root: crates/ruff_python_parser
    paths:
      - src/**
---

# Ranged Start Offset Accessor Pattern for Syntax Location Derivation: Codebase Restrict Invocations Start Offset Methods

Date: 2025-05-18
Deciders: Detection Pipeline (automated)

## Scope Paths

Root: `crates/ruff_python_parser`

Applies to:
- `src/**`

## Context

- Static pattern detection flagged recurring start accessor invocations across parser, lexer, and AST recovery modules under tracing and profiling heuristics.
- In lexical and syntactic analysis workflows, source positions must be accurately captured from token and node boundaries to support AST construction and error diagnostics.
- The observed invocations query text position offsets from ranged syntax tokens rather than initiating runtime tracing or execution profiling lifecycles.
- Maintaining clear architectural separation between syntax range positioning and runtime execution tracing ensures analytical components remain lightweight and decoupled.

## Problem Statement

Static analysis heuristics frequently misclassify text range boundary queries as runtime tracing spans due to common method naming conventions. When parser components navigate source tokens and recover from syntax errors, they require exact text offsets, yet mistaking these operations for operational tracing leads to incorrect architectural assumptions regarding telemetry overhead and runtime observability.

## Decision

- **R-420E4E2A-001** MUST: The codebase MUST restrict invocations of start offset methods on syntax elements strictly to lexical range calculation and AST location mapping, avoiding semantic entanglement with runtime tracing or profiling subsystems.

## Policy Block

In scope:

- Lexical analysis, token processing, and syntax tree parsing components requiring text range position derivations.
- Parser error recovery and diagnostic reporting workflows needing coordinate offsets.

Out of scope:

- Runtime execution profiling, distributed tracing spans, and operational metric collectors.
- Application runtime logging and external observability pipelines.

## Rationale

- Differentiating lexical text range offsets from execution tracing preserves clarity around parser performance characteristics and avoids unnecessary telemetry dependencies in pure parsing libraries.
- Consistent utilization of ranged start position accessors ensures uniform error reporting across syntax validation components.
- Treating range start queries as pure in-memory offset arithmetic prevents introducing external observability overhead into the parsing hot path.

## Consequences

Positive:

- Zero runtime overhead in parsing and lexical analysis routines since range queries remain simple integer offset lookups.
- Deterministic text range tracking for syntax errors and AST nodes across all parsing modes.
- Clear boundary definition between compilation-time syntax diagnostics and operational observability.

Negative:

- Static analysis tools may continue to generate false-positive tracing detections based on method signature overlap.
- Parser recovery code remains tightly coupled to token and node range data structures.

## Alternatives

- Instrument parser recovery and token processing with formal runtime tracing spans and span lifecycle methods. (rejected)
  Rejected because: Introducing runtime tracing into lexical analysis and parser inner loops imposes unacceptable latency and memory allocation overhead in high-throughput compilation.
  When valid: Only during isolated performance benchmarking or deep parser debugging sessions where execution profiling is explicitly mandated.
- Manual tracking of raw integer byte indices throughout parsing functions without dedicated ranged abstractions. (rejected)
  Rejected because: Raw index tracking increases error rates in coordinate derivation and leads to inconsistent diagnostic spans across parser modules.
  When valid: In minimal single-pass tokenizers without AST generation or error recovery requirements.

## Risks

- Continued misinterpretation of range boundary queries by automated architecture analysis pipelines as tracing mechanisms.
  Mitigation: Document architectural boundaries in module documentation and annotate automated scanning configurations with taxonomy exclusions.
  Owner: compiler engineering team
- Inaccurate range boundary derivation during syntax error recovery leading to misaligned diagnostic underlines.
  Mitigation: Maintain comprehensive snapshot and unit test suites covering token boundaries and error offsets.
  Owner: compiler engineering team

## Implementation Notes

- DISCOVERY POLICY (MANDATORY): This ADR omits all tool names, file names, commands, package managers, and version numbers. The consumer MUST derive them from the project repository.

LOCK-VERSION GROUNDING (MANDATORY) — before writing code that uses a versioned library, execute in order:
1. Find the dependency manifest in the repo. It declares ranges, not installed versions.
2. Identify the build tool from the manifest.
3. Inspect the repository lock or resolution artifact to determine the exact resolved version. This artifact is authoritative; build-tool output only verifies the active environment matches it.
4. Look up the official documentation, changelog, or public API reference for that exact version. Do not use training-data recall — fetch or search the public internet for version-specific docs.
5. Confirm every API, class, or function you will call exists in that exact version's documentation before using it.
6. For version-sensitive behavior, re-run steps 3-5 per dependency at point of use.
- Developers must access syntax entity coordinates via ranged start methods rather than recalculating offsets from slice lengths.
- When implementing error recovery paths, ensure the start offset corresponds to the opening delimiter or first relevant token of the failed production.

## Continuation Context

Verify commands:

- Discover and run the project's test suite to ensure all syntax parsing and token offset test suites pass without regression.
- Discover and run the static analysis checks in the repository to confirm compliance with range coordinate handling conventions.

Accept when:

- All unit and snapshot test suites for parsing and lexical analysis pass with zero failures.
- Syntax error diagnostics accurately reflect the start boundaries of unexpected tokens.

## Enforcement

- Verified by: Automated continuous integration test suites verifying parser snapshot accuracy and offset derivations.
- Verified by: Peer code review evaluating syntax recovery logic and ranged coordinate usage.
- Violation handling: Code reviews will reject pull requests that introduce execution tracing overhead into parser loops or bypass ranged offset accessors.
- Exception process: Exceptions for parser diagnostic tracing or profiling require architectural review and approval from the compiler engineering team.
