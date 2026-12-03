---
version: 2
name: 4a55b654-a8db-463d-9bf9-4b2d8b495eb8-display-list-internal-module-adoption-for-terminal-snippet-rendering-before-implementing-modifying-code-that-interacts
description: "display_list Internal Module Adoption for Terminal Snippet Rendering: Before Implementing Modifying Code That Interacts"
metadata:
  actual:
    adr_id: 4a55b654-a8db-463d-9bf9-4b2d8b495eb8
    status: accepted
    candidate_group_id: 3ca884e5-33cc-4deb-a92a-577e2c6ddf34
    evidence:
      source: deep
  scope:
    root: crates/ruff_annotate_snippets
    paths:
      - src/renderer/**
---

# display_list Internal Module Adoption for Terminal Snippet Rendering: Before Implementing Modifying Code That Interacts

Date: 2025-05-18
Deciders: Detection Pipeline (automated)

## Scope Paths

Root: `crates/ruff_annotate_snippets`

Applies to:
- `src/renderer/**`

## Context

- Diagnostic message rendering requires translating structured snippet data into visually aligned terminal output with source line context, annotations, and margins.
- Directly writing terminal escape sequences and margins from high-level snippet structures creates tight coupling between message domain logic and terminal display quirks.
- Calculations for character alignment, line numbering margins, and terminal width boundaries necessitate a distinct intermediate layout stage prior to string formatting.

## Problem Statement

Emitting diagnostic messages directly from high-level snippet representations into formatted terminal strings couples snippet semantics with terminal presentation concerns, resulting in duplicated margin calculations, inconsistent column alignment across unicode characters, and difficulty maintaining separate plain and styled output variants.

## Decision

- **R-4A55B654-001** MUST: Before implementing or modifying code that interacts with versioned external layout dependencies, developers MUST discover the workspace dependency manifest and verify the resolved version within the repository lock artifact.

## Policy Block

In scope:

- Rendering diagnostic code snippets, annotations, margins, and source highlights destined for terminal or text output.
- Formatting pipelines supporting multiple output variations such as plain text, styled ANSI text, and anonymized line numbers.

Out of scope:

- Internal diagnostic message construction and abstract syntax tree traversal prior to rendering.
- Direct machine-readable serialization formats such as JSON or structured log emission where terminal column alignment is not required.

## Rationale

- Introducing the display list intermediate module isolates layout and line calculation from terminal emission contracts.
- Terminal width constraints and unicode character widths are reliably resolved prior to applying styling attributes or margin prefixes.
- Formatting abstractions can implement standard display traits across multiple output modes without repeating line indexing and snippet parsing logic.

## Consequences

Positive:

- Decouples snippet semantic structures from terminal presentation concerns such as styling and column wrapping.
- Enables consistent column width calculations across single-width and multi-column unicode characters prior to emission.
- Supports multiple rendering formats such as plain text and styled output through a unified intermediate representation.

Negative:

- Intermediate memory allocations are required to construct the display list before final text serialization.
- Adding new snippet presentation elements requires updating both the intermediate display list model and all consumer renderers.

## Alternatives

- Direct text emission from snippet messages straight to terminal output formatting strings (rejected)
  Rejected because: Couples diagnostic semantic structures directly to ANSI styling and line-number layout, preventing unified column calculations and reusable plain or styled output variants
  When valid: Acceptable only in trivial command-line utilities where message layout consists of single unstructured log lines
- Third-party terminal layout engine integration instead of an internal display list representation (rejected)
  Rejected because: Introduces heavyweight external dependencies and opinionated layout constraints that exceed the domain requirements of diagnostic code annotation
  When valid: Acceptable when rendering full-screen terminal user interfaces with interactive cursor controls and complex windowing panels

## Risks

- Allocating intermediate display structures for very large diagnostic batches could introduce memory overhead.
  Mitigation: Employ borrowed string slices and copy-on-write references within display list structures to eliminate redundant text cloning.
  Owner: engineering team
- Inaccurate column width calculations for complex unicode characters could disrupt visual alignment in formatted margins.
  Mitigation: Centralize column width calculations using dedicated unicode display width abstractions tested against wide character fixtures.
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
- Construct display list items using borrowing techniques such as copy-on-write strings to minimize unnecessary string allocations during layout creation.
- Ensure that width computations account for terminal boundaries using character column width contracts before finalizing display list lines.

## Continuation Context

Verify commands:

- Discover the workspace build and test execution scripts from repository configuration files and run all test targets covering snippet rendering modules.
- Locate the project linter and static verification commands to confirm compliance with module visibility and formatting contracts across renderer components.

Accept when:

- All unit and integration tests covering the intermediate display list generation and rendering backends pass without errors.
- Static analysis and lint checks verify that direct snippet rendering bypasses do not exist in renderer entry points.
- Rendering outputs accurately match expected terminal column widths across multi-column and wide-character test fixtures.

## Enforcement

- Verified by: Automated continuous integration test suites validating snippet rendering outputs against snapshot fixtures.
- Verified by: Static analysis rules and peer architectural reviews verifying that rendering entry points consume intermediate display list structures.
- Violation handling: Pull requests introducing direct emission from snippet messages to output streams without using the display list representation must be rejected.
- Violation handling: Code review feedback must require refactoring formatting logic into intermediate display list elements before merging.
- Exception process: Submit an architectural change proposal detailing why intermediate display list generation cannot meet specific throughput or structural rendering constraints.
- Exception process: Obtain formal sign-off from the tooling architecture review team before implementing any direct bypass to terminal formatting.
