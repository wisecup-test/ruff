---
version: 2
name: 4e78d333-bdef-4ca7-b86a-0bcffda77e56-ruff-formatter-printer-sourcemapgeneration-adoption-before-integrating-modifying-references-ruff-formatter
description: "ruff_formatter::printer::SourceMapGeneration Adoption: Before Integrating Modifying References Ruff Formatter"
metadata:
  actual:
    adr_id: 4e78d333-bdef-4ca7-b86a-0bcffda77e56
    status: accepted
    candidate_group_id: 61df4831-2c08-4a0d-bcc5-632b28d142e2
    evidence:
      source: deep
  scope:
    root: crates/ruff_python_formatter
    paths:
      - src/**
---

# ruff_formatter::printer::SourceMapGeneration Adoption: Before Integrating Modifying References Ruff Formatter

Date: 2025-05-18
Deciders: Detection Pipeline (automated)

## Scope Paths

Root: `crates/ruff_python_formatter`

Applies to:
- `src/**`

## Context

- Language-specific formatting modules require consistent printer state configuration when emitting formatted syntax constructs and computing partial formatting ranges.
- Delegating source map generation parameters directly to ruff_formatter::printer::SourceMapGeneration ensures that token location tracking is standardized across distinct formatting passes.
- Centralizing printer location abstractions prevents divergent source coordinate tracking mechanisms between isolated string formatting logic and range formatting boundaries.

## Problem Statement

Formatting subsystems need to handle diverse formatting requests, ranging from individual docstrings to arbitrary node ranges, while reliably coordinating printer source map generation. Without a shared printer abstraction, language-specific formatting routines risk reimplementing ad-hoc source coordinate mapping or coupling formatting passes to concrete printer implementations.

## Decision

- **R-4E78D333-001** MUST: Before integrating or modifying references to ruff_formatter, engineers MUST inspect the repository dependency manifest and authoritative lock artifact to verify the exact resolved version and ensure required public APIs exist in that resolved version.

## Policy Block

In scope:

- Code formatting modules and range formatting routines that invoke the shared printer pipeline.
- Transformations that generate or track source coordinate mappings during token emission.

Out of scope:

- AST analysis passes that do not interface with formatting printer output.
- Diagnostic lint rules that operate solely on source tokens without printing.

## Rationale

- Observation of ruff_formatter::printer::SourceMapGeneration across multiple formatting units confirms a deliberate decision to rely on a shared printer coordinate mapping contract.
- Reusing the shared printer module SourceMapGeneration abstraction eliminates redundant position tracking across docstring and range formatting components.
- Coupling coordinate tracking to the dedicated printer library standardizes source map generation across both full-file and sub-range formatting workflows.

## Consequences

Positive:

- Provides a unified contract for source map generation across diverse formatting passes.
- Prevents inconsistent source position emissions between full-file formatting and partial range formatting.
- Simplifies maintenance by centralizing printer configuration abstractions in the dedicated formatting engine module.

Negative:

- Creates direct architectural coupling between language-specific formatting modules and the printer module configuration types.
- Requires formatting submodules to adhere to upstream interface changes in the shared printer library.

## Alternatives

- Independent language-specific source coordinate tracking implementations (rejected)
  Rejected because: Increases maintenance burden and risks drift in source map coordinate emission between different formatting targets.
  When valid: Valid only when the printer engine does not support the required language-specific location semantics.
- Global mutable source mapping state across formatting passes (rejected)
  Rejected because: Introduces concurrency hazards and complicates re-entrant formatting passes across nested constructs.
  When valid: Valid only in single-threaded, strictly linear non-nested printer architectures.

## Risks

- Breaking changes in the printer library SourceMapGeneration interface could disrupt dependent formatting modules.
  Mitigation: Adhere to lock-version verification and run comprehensive test suites before updating printer dependency versions.
  Owner: engineering team
- Overhead from unnecessary source map computation in formatting contexts that do not require source coordinates.
  Mitigation: Configure SourceMapGeneration flags to suppress coordinate tracking in non-mapped formatting invocations.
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
- Ensure that formatting functions pass SourceMapGeneration options through printer configuration contexts during invocation rather than caching state.
- Validate that docstring and range formatting unit tests verify accurate source position alignment when source mapping options are enabled.

## Continuation Context

Verify commands:

- Discover the workspace build and test execution runner from project configuration and run all unit tests targeting the formatting modules.
- Execute the repository code quality and static analysis verification suite to confirm compliance with printer module API contracts.

Accept when:

- All formatting test suites execute successfully with clean exit status.
- Static analysis confirms all source map configurations strictly utilize ruff_formatter::printer::SourceMapGeneration without undefined references or type errors.

## Enforcement

- Verified by: Continuous integration test passes and static analysis checks.
- Verified by: Architectural peer review of all pull requests modifying printer integration or formatting passes.
- Violation handling: Pull requests introducing ad-hoc source map tracking or bypassing SourceMapGeneration will fail review and require refactoring to use the shared abstraction.
- Exception process: Architectural exceptions require formal RFC review and approval by the core maintainers detailing why the shared printer contract cannot support the use case.
