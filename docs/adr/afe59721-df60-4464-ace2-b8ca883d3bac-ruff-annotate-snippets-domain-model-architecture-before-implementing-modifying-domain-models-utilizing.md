---
version: 2
name: afe59721-df60-4464-ace2-b8ca883d3bac-ruff-annotate-snippets-domain-model-architecture-before-implementing-modifying-domain-models-utilizing
description: "ruff_annotate_snippets Domain Model Architecture: Before Implementing Modifying Domain Models Utilizing"
metadata:
  actual:
    adr_id: afe59721-df60-4464-ace2-b8ca883d3bac
    status: accepted
    candidate_group_id: 79bacfaf-fc3f-4593-8ce9-0619a22fbd99
    evidence:
      source: deep
  scope:
    root: crates/ruff_annotate_snippets
    paths:
      - src/**
---

# ruff_annotate_snippets Domain Model Architecture: Before Implementing Modifying Domain Models Utilizing

Date: 2025-05-18
Deciders: Detection Pipeline (automated)

## Scope Paths

Root: `crates/ruff_annotate_snippets`

Applies to:
- `src/**`

## Context

- The project requires consistent and readable diagnostic snippet reporting for linter and compiler messages across varied terminal environments.
- Diagnostic representations involve multiple interdependent concerns, including source snippet slicing, margin alignment, line numbering, and terminal styling.
- Domain entities across the snippet formatting subsystem require standard structural behaviors such as equality, cloning, and formatting without maintaining error-prone manual trait implementations.
- Centralizing diagnostic data modeling in a dedicated workspace module establishes a cohesive boundary between diagnostic analysis and visual rendering.

## Problem Statement

Manual implementation of foundational data traits across diagnostic snippet domain entities leads to redundant boilerplate, inconsistent equality or formatting semantics, and tight coupling between diagnostic data structures and terminal rendering logic.

## Decision

- **R-AFE59721-001** MUST: Before implementing or modifying domain models utilizing external or workspace dependencies, the consumer MUST inspect the repository lock artifact to verify the exact resolved versions of all dependencies and validate API compatibility against official documentation.

## Policy Block

In scope:

- Definition of diagnostic snippet domain models, message structures, and display lists within diagnostic rendering modules.
- Renderer formatting components translating diagnostic representations into terminal or text output.

Out of scope:

- Generic non-snippet logging or unstructured console output.
- Internal lint rule analysis logic operating prior to diagnostic snippet construction.

## Rationale

- Declarative macro derivations across domain entities ensure uniform structural trait implementations while eliminating manual boilerplate across snippet and renderer types.
- Isolating diagnostic data structures into structured message and display-list models prevents terminal styling concerns from leaking into core diagnostic domain logic.
- Standardizing formatting contracts around core display and write traits provides interoperability with standard output streams while maintaining controlled configuration over terminal width and styling.

## Consequences

Positive:

- Eliminates boilerplate code by deriving standard traits across domain structures.
- Enforces a clear architectural boundary between diagnostic snippet domain representations and terminal rendering drivers.
- Enables clean separation of concerns among display list compilation, margin alignment, and buffer styling.

Negative:

- Increases compile-time macro expansion overhead across the domain crate.
- Tightly couples snippet rendering components to the internal display-list domain schema.

## Alternatives

- Implement manual trait definitions for all snippet and renderer domain types (rejected)
  Rejected because: Manual trait implementations introduce extensive maintenance overhead, risk inconsistent behavior across types, and increase the likelihood of drift between domain representations.
  When valid: Valid only when custom non-standard trait semantics or specialized allocation strategies are strictly required.
- Render terminal diagnostics directly from raw source strings without an intermediate display-list domain model (rejected)
  Rejected because: Direct rendering couples formatting, terminal styling, and text measurement directly to raw diagnostic inputs, preventing flexible output modes such as anonymized line numbers or plain text rendering.
  When valid: Valid for single-line unstructured log outputs where snippet alignment and multi-line annotation are not needed.

## Risks

- Macro derivation overhead may incrementally increase compilation times across the workspace.
  Mitigation: Restrict derived traits to necessary standard behaviors and avoid unbounded macro nesting on large struct hierarchies.
  Owner: engineering team
- Schema evolution in domain models like DisplayList or Message may require coordinated updates across all renderer submodules.
  Mitigation: Maintain strict public API contracts on constructor methods and isolate renderer-specific state within dedicated submodules.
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
- Structure domain entities to separate diagnostic data gathering from terminal buffer rendering, utilizing copy-on-write wrappers and range slices where possible to minimize runtime allocation during snippet emission.
- Expose rendering modes through cohesive public builder or constructor methods rather than exposing mutable internal buffer state directly to calling code.

## Continuation Context

Verify commands:

- Discover and run the repository test suite targeting the snippet annotation and rendering domain crate.
- Discover and execute the repository static analysis or linting suite to verify compliance of derived traits and styling contracts.

Accept when:

- All unit and integration tests across snippet representation and rendering modules pass without regressions.
- Static analysis checks confirm declarative derive attributes are consistently applied to all domain structures without undocumented manual overrides.

## Enforcement

- Verified by: Continuous integration automated test suites and linter checks.
- Verified by: Peer code review for changes affecting domain models or public rendering contracts.
- Violation handling: Merge rejection for changes introducing manual trait implementations where standard macro derivation suffices.
- Violation handling: Required refactoring during code review to restore separation between domain data structures and terminal rendering logic.
- Exception process: Explicit architecture review and approval documented in the change request when specialized trait implementations or non-standard styling pipelines are demonstrably necessary.
