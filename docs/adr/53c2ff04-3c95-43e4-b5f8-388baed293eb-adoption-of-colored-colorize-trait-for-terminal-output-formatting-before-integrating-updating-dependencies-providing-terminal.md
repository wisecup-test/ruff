---
version: 2
name: 53c2ff04-3c95-43e4-b5f8-388baed293eb-adoption-of-colored-colorize-trait-for-terminal-output-formatting-before-integrating-updating-dependencies-providing-terminal
description: "Adoption of Colored Colorize Trait for Terminal Output Formatting: Before Integrating Updating Dependencies Providing Terminal"
metadata:
  actual:
    adr_id: 53c2ff04-3c95-43e4-b5f8-388baed293eb
    status: accepted
    candidate_group_id: 24556dcf-79bf-4bea-b13e-a5601d478a9f
    evidence:
      source: deep
  scope:
    root: crates/ruff_linter
    paths:
      - src/**
---

# Adoption of Colored Colorize Trait for Terminal Output Formatting: Before Integrating Updating Dependencies Providing Terminal

Date: 2025-05-18
Deciders: Detection Pipeline (automated)

## Scope Paths

Root: `crates/ruff_linter`

Applies to:
- `src/**`

## Context

- Diagnostic emitters, configuration validators, and logging modules require visual distinction to emphasize errors, warnings, and source code locations in terminal output.
- Inlining raw terminal control codes across independent diagnostic emitter modules leads to maintenance overhead and rendering inconsistencies across different terminal environments.
- The codebase standardizes on the Colorize extension trait from the colored crate across grouped diagnostic formatting, linter orchestration, configuration validation, and logging subsystems.

## Problem Statement

Emitting diagnostic messages, linter warnings, and logging events without structured terminal styling makes output difficult for users to parse quickly, while ad-hoc manual ANSI escape sequences across disparate modules result in brittle, unmaintainable code.

## Decision

- **R-53C2FF04-001** MUST: Before integrating or updating dependencies providing terminal styling, consumers MUST inspect the project lock artifact to resolve the authoritative locked dependency version and confirm API availability against version documentation.

## Policy Block

In scope:

- Formatting and emitting diagnostic messages, syntax errors, and configuration warnings intended for terminal display.
- Terminal logging and console reporting subsystems within the linter codebase.

Out of scope:

- Machine-readable output formats such as structured JSON or serialized diagnostic streams.
- Core abstract syntax tree parsing and semantic evaluation modules that do not perform terminal display rendering.

## Rationale

- Adopting the Colorize extension trait establishes an ergonomic, fluent interface for styling string slices and displayable types across CLI reporting modules.
- Consolidating terminal coloring logic behind an established abstraction avoids manual ANSI string construction and simplifies disabling or enabling terminal colors based on output context.
- Evidence across diagnostic message grouping, pyproject.toml validation, linter coordination, and logging demonstrates consistent adoption across distinct terminal-facing boundaries.

## Consequences

Positive:

- Unifies terminal text styling and color formatting under a single declarative extension trait API.
- Eliminates duplicated, error-prone manual ANSI escape sequences across diagnostic formatters and logging facilities.
- Improves human readability and visual hierarchy of CLI error messages and lint diagnostics.

Negative:

- Introduces an external dependency coupling across core diagnostic and logging modules.
- Requires active terminal capability checks to ensure colored output does not pollute non-interactive streams.
- Visual formatting changes across dependency versions can invalidate snapshot test suites.

## Alternatives

- Manual ANSI escape sequence generation (rejected)
  Rejected because: Inlining raw ANSI escape sequences across diagnostic emitters increases error rates, degrades readability, and complicates cross-platform terminal compatibility.
  When valid: Applicable only in zero-dependency environments where third-party libraries cannot be compiled.
- Full-screen terminal manipulation libraries (rejected)
  Rejected because: Full-screen terminal control frameworks introduce excessive dependency overhead and state management complexity unnecessary for streaming line-based diagnostic output.
  When valid: Applicable when constructing interactive full-screen terminal user interfaces requiring direct cursor control.

## Risks

- Terminal escape sequences may corrupt machine-readable output or piped non-interactive streams if emitted unconditionally.
  Mitigation: Ensure output formatters check terminal capabilities and respect user flags to disable ANSI escapes when emitting to pipes or files.
  Owner: engineering team
- Upstream styling changes across library versions may alter visual presentation and cause snapshot test churn.
  Mitigation: Enforce exact locked dependency versions through repository resolution artifacts and validate output with snapshot regression tests.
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
- Import the Colorize extension trait into modules requiring terminal text styling for displayable content.
- Ensure message emitters verify whether color output is active before applying color styling to output streams consumed by non-interactive environments.

## Continuation Context

Verify commands:

- # Discover and execute project test suite from repository configuration to verify diagnostic formatting discovery_runner test --all
- # Discover and run repository static analysis checks to verify consistent styling trait usage discovery_runner lint

Accept when:

- Automated test suites pass without color formatting regressions in diagnostic output.
- All diagnostic message formatting modules import and utilize the Colorize trait without raw ANSI sequence escapes.
- Snapshot test suites verify that styled diagnostic output matches expected terminal representations across test fixtures.

## Enforcement

- Verified by: Automated test suites and snapshot verification in continuous integration pipelines.
- Verified by: Static analysis checks and peer code review of diagnostic message emitters and logging modules.
- Violation handling: Pull requests introducing raw ANSI escape sequences or unapproved terminal formatting mechanisms will be blocked until refactored to use the standard extension trait.
- Exception process: Requests to use alternative styling mechanisms or raw terminal controls must be submitted via architecture review with justification demonstrating why the standard extension trait is insufficient.
