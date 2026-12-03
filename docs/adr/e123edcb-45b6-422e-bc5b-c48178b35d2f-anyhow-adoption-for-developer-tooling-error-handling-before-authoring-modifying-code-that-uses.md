---
version: 2
name: e123edcb-45b6-422e-bc5b-c48178b35d2f-anyhow-adoption-for-developer-tooling-error-handling-before-authoring-modifying-code-that-uses
description: "anyhow Adoption for Developer Tooling Error Handling: Before Authoring Modifying Code That Uses"
metadata:
  actual:
    adr_id: e123edcb-45b6-422e-bc5b-c48178b35d2f
    status: accepted
    candidate_group_id: 999bdbd0-aefc-4386-bb3a-3f26d6770c85
    evidence:
      source: deep
  scope:
    root: crates/ruff_dev
    paths:
      - src/**
---

# anyhow Adoption for Developer Tooling Error Handling: Before Authoring Modifying Code That Uses

Date: 2025-05-18
Deciders: Detection Pipeline (automated)

## Scope Paths

Root: `crates/ruff_dev`

Applies to:
- `src/**`

## Context

- Developer tooling commands and code generation routines interact with diverse failure modes including file system I/O, source parsing, and code generation.
- Internal command-line utilities prioritize clean diagnostic output and rapid propagation over programmatic error inspection.
- Static evidence across multiple tooling files indicates consistent adoption of anyhow::Result for handling fallible operations.

## Problem Statement

Developer utilities and code generators interact with various external and internal subsystems, each producing distinct error types. Manually creating and maintaining domain-specific error enums for internal developer tools introduces substantial boilerplate and maintenance friction without providing caller value. A unified, flexible error propagation strategy is required across developer-facing commands.

## Decision

- **R-E123EDCB-001** MUST: Before authoring or modifying code that uses the adopted error handling library, the consumer MUST inspect the repository dependency manifest and resolution lock artifact to verify the exact resolved version.

## Policy Block

In scope:

- Developer CLI tooling commands, source code generators, and diagnostic utility modules.

Out of scope:

- Core library crates, public-facing APIs, and reusable engine components requiring structured domain error enumerations.

## Rationale

- Adopting anyhow::Result simplifies error propagation across distinct subroutines such as token generation, AST printing, and markdown documentation generation.
- Evidence from six developer tooling files confirms a pervasive architectural convention of leveraging flexible error return types across utility command boundaries.
- The pattern reduces cognitive overhead for internal tooling contributors while preserving detailed diagnostic traces.

## Consequences

Positive:

- Eliminates redundant error type declarations across internal developer commands and scripts.
- Enables seamless error propagation across heterogeneous I/O, parsing, and code generation boundaries.
- Provides consistent contextual error reporting across all developer utility workflows.

Negative:

- Error variants cannot be exhaustively pattern matched by callers without explicit downcasting.
- Potential for uncurated error messages leaking low-level internal runtime details to CLI end users.

## Alternatives

- Custom Domain Error Enums for Developer Tooling (rejected)
  Rejected because: Requires extensive boilerplate definitions and manual error conversions that add maintenance overhead without providing value for internal developer commands.
  When valid: When public library crates require programmatic, strongly-typed error differentiation by external consumers.
- Standard Library Boxed Dynamic Error Trait Objects (rejected)
  Rejected because: Lacks ergonomic context-attachment capabilities and structured stack backtrace capture available in dedicated error handling modules.
  When valid: When zero external dependencies is a strict requirement for low-level foundational components.

## Risks

- Developers might inappropriately introduce dynamic error propagation into core library crates where exhaustive pattern matching is necessary.
  Mitigation: Define clear module boundaries and architecture policies preventing the adoption of untyped dynamic errors in core crates.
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
- Utilize context extension methods on fallible operations to provide clear diagnostic failure descriptions.
- Keep error return types standardized at public module boundaries within tooling components.

## Continuation Context

Verify commands:

- Discover the repository test runner from project configuration files and execute the test suite for developer tooling modules.
- Discover the repository static analyzer and verify that all tooling entry point signatures conform to the standardized return type.

Accept when:

- All unit tests in developer tooling modules pass cleanly without reporting unhandled panics.
- Static analysis and compilation checks confirm that tooling command entry points return anyhow::Result for error propagation.

## Enforcement

- Verified by: Continuous integration test suites and static analysis checks.
- Verified by: Peer code review prior to merging changes in developer tooling modules.
- Violation handling: Pull requests introducing bespoke error types for internal tooling commands will be flagged during code review and blocked in automated pipeline checks.
- Exception process: Exceptions for non-standard error return types require engineering team review through the standard merge request approval workflow.
