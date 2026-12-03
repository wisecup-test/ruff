---
version: 2
name: a9cbff43-feff-4ba6-b03b-104cc4b7996b-ruff-annotate-snippets-diagnostic-renderer-api-contract-public-diagnostic-messages-construct-structured-message
description: "ruff_annotate_snippets Diagnostic Renderer API Contract: Public Diagnostic Messages Construct Structured Message"
metadata:
  actual:
    adr_id: a9cbff43-feff-4ba6-b03b-104cc4b7996b
    status: accepted
    candidate_group_id: 02291779-fef5-4bcc-a354-f9796adac722
    evidence:
      source: deep
  scope:
    root: crates/ruff_annotate_snippets
    paths:
      - src/**
---

# ruff_annotate_snippets Diagnostic Renderer API Contract: Public Diagnostic Messages Construct Structured Message

Date: 2025-05-18
Deciders: Detection Pipeline (automated)

## Scope Paths

Root: `crates/ruff_annotate_snippets`

Applies to:
- `src/**`

## Context

- The codebase requires structured, human-readable terminal and text diagnostics that accommodate varied display capabilities and terminal widths.
- Directly coupling diagnostic data generation with terminal styling and formatting creates tight coupling and impedes programmatic inspection or plain-text fallback.
- The ruff_annotate_snippets module defines a dedicated public contract that isolates diagnostic message modeling from rendering and stylesheet concerns.

## Problem Statement

Diagnostic generation in compiler and linter tooling requires rendering annotated code snippets across heterogeneous environments, including styled terminal outputs and plain-text buffers. Without a unified public API separating snippet data modeling from rendering mechanics, diagnostic producers become entangled with layout calculations, terminal width limits, and styling options.

## Decision

- **R-A9CBFF43-001** MUST: Public diagnostic messages MUST construct structured Message instances containing snippets and optional identifiers with URLs before passing them to the DisplayList rendering pipeline.

## Policy Block

In scope:

- Public API consumers and internal modules constructing or rendering annotated code snippets and diagnostic messages.
- Diagnostic output subsystems generating terminal-formatted or plain-text diagnostic annotations.

Out of scope:

- Low-level AST parsing and rule checking routines that produce raw source spans without generating user-facing snippet displays.
- Diagnostic reporting backends that consume non-textual machine formats such as structured JSON or serialized event streams.

## Rationale

- Separating the diagnostic snippet data model from Renderer configurations enables consistent formatting across both plain and styled terminal outputs.
- Exposing DisplayList and standard Display trait implementations allows seamless integration with existing text-formatting abstractions without leaking internal rendering buffers.
- Configurable rendering parameters for anonymized line numbers and terminal width allow predictable diagnostic rendering across interactive terminals and automated test harnesses.

## Consequences

Positive:

- Decouples snippet creation logic from terminal rendering, color styling, and column wrapping concerns.
- Provides standardized plain and styled rendering constructors with consistent margin and line number formatting.
- Enables deterministic text output verification through anonymized line numbers and custom terminal widths.

Negative:

- Requires callers to construct intermediate Message and snippet data structures prior to emission.
- Adds an architectural abstraction layer between raw source span generation and final string output.

## Alternatives

- Direct inline string formatting and ANSI code interpolation within diagnostic generation rules (rejected)
  Rejected because: Tightly couples diagnostic evaluation with terminal presentation, preventing plain-text extraction and custom layout formatting.
  When valid: Valid in minimal standalone scripts where diagnostic presentation requires no configuration or styling variations.
- Monolithic diagnostic formatter without configurable plain and styled constructors (rejected)
  Rejected because: Prevents flexible adaptation across headless CI environments, test runners, and interactive terminal sessions.
  When valid: Valid when target output environments are guaranteed to remain invariant.

## Risks

- Inconsistent terminal width configuration across different emission contexts may produce unexpected line wrapping.
  Mitigation: Standardize default terminal width settings on the Renderer contract and expose explicit term_width overrides.
  Owner: engineering team
- Performance overhead from constructing intermediate snippet models and DisplayList structures during high-volume linting passes.
  Mitigation: Optimize snippet struct allocations and derive lightweight data models that defer formatting until final emission.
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
- Construct diagnostic snippets using Message builder methods and pass them to Renderer instances configured for the target presentation mode.
- Implement or derive standard traits on snippet data models to facilitate transformations between diagnostic producers and presentation renderers.

## Continuation Context

Verify commands:

- Discover and execute the repository unit and integration test suites validating snippet rendering behavior across plain and styled outputs.
- Discover and run the project code formatting and lint verification tasks to confirm public API signatures adhere to workspace standards.

Accept when:

- Snippet rendering tests pass across plain and styled emission modes without formatting regressions.
- Public API contracts for Renderer, Message, and DisplayList conform to workspace design and documentation criteria.

## Enforcement

- Verified by: Automated continuous integration test pipelines verifying snippet rendering contracts.
- Verified by: Peer code review for changes affecting public module exports and renderer interfaces.
- Violation handling: Build and test suite failures block integration of non-compliant public API modifications.
- Violation handling: Code review revisions require alignment with Renderer and Message contract standards.
- Exception process: Proposals for bypassing the public snippet contract must be submitted to the core architecture maintainers with documented justification.
