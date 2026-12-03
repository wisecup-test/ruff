---
version: 2
name: 5b84bc94-c857-4c4f-9b0e-31c0974235c0-adoption-of-anstyle-for-diagnostic-output-styling-consumer-inspect-repository-dependency-lock-artifact
description: "Adoption of anstyle for Diagnostic Output Styling: Consumer Inspect Repository Dependency Lock Artifact"
metadata:
  actual:
    adr_id: 5b84bc94-c857-4c4f-9b0e-31c0974235c0
    status: accepted
    candidate_group_id: e2c1e4a5-353e-4382-b9e9-f2b36cc01d84
    evidence:
      source: deep
  scope:
    root: crates/ruff_annotate_snippets
    paths:
      - src/renderer/**
---

# Adoption of anstyle for Diagnostic Output Styling: Consumer Inspect Repository Dependency Lock Artifact

Date: 2025-05-18
Deciders: Detection Pipeline (automated)

## Scope Paths

Root: `crates/ruff_annotate_snippets`

Applies to:
- `src/renderer/**`

## Context

- Diagnostic snippet rendering requires consistent terminal text styling across varied diagnostic reporting components.
- Embedding raw terminal control sequences directly into output buffers degrades maintainability and complicates multi-target formatting.
- Centralized styling definitions enable theme customizability and predictable rendering behavior across the subsystem.

## Problem Statement

Diagnostic output rendering requires robust, modular terminal styling without embedding hardcoded terminal sequences or incurring excessive framework overhead.

## Decision

- **R-5B84BC94-001** MUST: The consumer MUST inspect the repository dependency lock artifact to resolve the authoritative version of the styling library before implementing or modifying styled output integrations.

## Policy Block

In scope:

- Diagnostic snippet rendering modules.
- Terminal output formatting components requiring styled text emission.

Out of scope:

- Non-styled text serialization and plain string manipulation routines.
- Subsystems operating outside terminal rendering and diagnostic reporting.

## Rationale

- The adoption of anstyle::Style provides an efficient, lightweight representation of terminal styles suitable for compiler and linter diagnostics.
- Coordinating styled buffer emission with standard formatting write interfaces maintains clean separation between text layout and color attributes.
- Encapsulating styling parameters within stylesheet structures ensures clean architectural boundaries between presentation rules and buffer construction.

## Consequences

Positive:

- Decouples visual presentation styling from core snippet formatting and text layout algorithms.
- Enables consistent styling attributes across all rendered diagnostics through centralized stylesheet structures.
- Leverages lightweight style structures compatible with standard writing interfaces like std::fmt::Write.

Negative:

- Introduces architectural dependency on an external styling abstraction library across rendering components.
- Developers must channel all styling operations through intermediate stylesheet definitions rather than inline formatting.

## Alternatives

- Directly embedding raw terminal escape sequences within formatting buffers (rejected)
  Rejected because: Direct escape sequences tightly couple rendering logic to specific terminal protocols, hinder dynamic styling disablement, and degrade maintainability.
  When valid: Minimal standalone scripts that do not require configurable or structured diagnostic rendering.
- Adopting a comprehensive full-screen terminal user interface framework (rejected)
  Rejected because: Interactive terminal application frameworks introduce heavy dependencies and event handling unnecessary for diagnostic snippet emission.
  When valid: Full-screen interactive terminal applications requiring complex cursor navigation and user event loops.

## Risks

- Upstream API changes in the styling library leading to interface drift or compilation breaks.
  Mitigation: Enforce lock-version grounding and automated continuous integration testing across all renderer test fixtures.
  Owner: Engineering team
- Inconsistent visual rendering across diverse terminal emulators with differing ANSI feature support.
  Mitigation: Ensure stylesheet definitions provide appropriate fallbacks when running in unstyled terminal environments.
  Owner: Engineering team

## Implementation Notes

- DISCOVERY POLICY (MANDATORY): This ADR omits all tool names, file names, commands, package managers, and version numbers. The consumer MUST derive them from the project repository.

LOCK-VERSION GROUNDING (MANDATORY) — before writing code that uses a versioned library, execute in order:
1. Find the dependency manifest in the repo. It declares ranges, not installed versions.
2. Identify the build tool from the manifest.
3. Inspect the repository lock or resolution artifact to determine the exact resolved version. This artifact is authoritative; build-tool output only verifies the active environment matches it.
4. Look up the official documentation, changelog, or public API reference for that exact version. Do not use training-data recall — fetch or search the public internet for version-specific docs.
5. Confirm every API, class, or function you will call exists in that exact version's documentation before using it.
6. For version-sensitive behavior, re-run steps 3-5 per dependency at point of use.
- Construct stylesheet structures that map semantic diagnostic elements to their corresponding anstyle::Style descriptors.
- Use standard formatted writing interfaces to ensure zero-cost compatibility between style descriptors and output buffers.

## Continuation Context

Verify commands:

- Discover the repository build tool from the project manifest and execute the test suite governing the snippet renderer modules.
- Discover and run the project code verification and linting commands to confirm proper trait derivations and module interface adherence.

Accept when:

- All automated test suites covering styled buffer output and stylesheet formatting pass successfully without regressions.
- Static analysis and code review confirm terminal styling representations rely exclusively on anstyle::Style via stylesheet abstractions rather than raw escape sequences.

## Enforcement

- Verified by: Automated continuous integration build checks and comprehensive test suite runs.
- Verified by: Peer code reviews focused on module boundary enforcement and style abstraction compliance.
- Violation handling: Pull requests introducing direct terminal escape sequences or unapproved styling libraries will fail automated checks.
- Violation handling: Code violations must be refactored to consume styling definitions through the designated stylesheet structures.
- Exception process: Submit an architecture review request detailing why anstyle::Style is insufficient for the targeted rendering context.
- Exception process: Obtain formal approval from the architecture review group before introducing alternative styling constructs.
