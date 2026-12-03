---
version: 2
name: 8cc52495-0a68-4207-98b7-ca492f2b31ba-adoption-of-lsp-types-for-language-server-protocol-data-modeling-engineers-verify-repository-dependency-manifest-inspect
description: "Adoption of lsp_types for Language Server Protocol Data Modeling: Engineers Verify Repository Dependency Manifest Inspect"
metadata:
  actual:
    adr_id: 8cc52495-0a68-4207-98b7-ca492f2b31ba
    status: accepted
    candidate_group_id: 31694a7f-6b01-4b13-9177-2cf867fedd82
    evidence:
      source: deep
  scope:
    root: crates/ty_server
    paths:
      - src/document/**
      - src/session/**
---

# Adoption of lsp_types for Language Server Protocol Data Modeling: Engineers Verify Repository Dependency Manifest Inspect

Date: 2025-05-18
Deciders: Detection Pipeline (automated)

## Scope Paths

Root: `crates/ty_server`

Applies to:
- `src/document/**`
- `src/session/**`

## Context

- The language server subsystem requires robust, specification-compliant representations of Language Server Protocol primitives for editor communication.
- Resource identification across session configurations and document range translations requires a canonical, protocol-aligned URI representation.
- Implementing custom protocol types or manual URI parsing risks protocol divergence and interoperability defects with editor clients.
- Adopting a dedicated protocol modeling library centralizes serialization and protocol validation logic within a shared specification crate.

## Problem Statement

The language server component must exchange protocol messages, track document positions, and manage session options across diverse editor clients without introducing divergent or non-standard protocol representations. Hand-rolling protocol schemas, serialization logic, and URI structures increases maintenance overhead, introduces protocol incompatibilities, and duplicates specification models.

## Decision

- **R-8CC52495-001** MUST: Engineers MUST verify the repository dependency manifest and inspect the authoritative lock artifact to resolve the exact locked version of the protocol library prior to implementing or extending protocol bindings.

## Policy Block

In scope:

- Language server protocol handling modules and session options components
- Document range calculations and URI resolution workflows across editor boundaries

Out of scope:

- Core compiler and syntax analysis engines operating independently of editor protocol concerns
- Stand-alone command-line formatting and linting utilities that do not participate in language server protocol communication

## Rationale

- Static analysis reveals consistent integration of lsp_types::Uri across both session options and document range modules within the language server implementation.
- Standardizing on lsp_types ensures strict adherence to the Language Server Protocol specification and avoids protocol incompatibilities with client editors.
- Reusing community-maintained protocol types eliminates repetitive serialization boilerplates and keeps type definitions synchronized with official protocol revisions.

## Consequences

Positive:

- Strict adherence to official Language Server Protocol specifications across session and document workflows.
- Reduced boilerplate through shared, pre-validated protocol primitives and standardized URI handling.
- Reliable interop with diverse editor clients without custom protocol translation layers.

Negative:

- Coupling of language server boundary types to external protocol crate updates and release cadences.
- Necessity of translating between internal compiler domain representations and protocol types at module boundaries.

## Alternatives

- Implement proprietary protocol structures and custom string-based URI wrappers (rejected)
  Rejected because: Custom protocol structures duplicate standard definitions, increase maintenance burden, and introduce risk of serialization bugs and protocol mismatches with editor clients.
  When valid: Valid only in embedded environments where protocol dependency footprint cannot be accommodated.
- Adopt generic URI and JSON-RPC libraries instead of protocol-specific schema bindings (rejected)
  Rejected because: Generic URI and serialization libraries lack Language Server Protocol domain types, requiring redundant mapping layers for positions, ranges, and session options.
  When valid: Valid for non-LSP network services or generic RPC endpoints.

## Risks

- Upstream protocol crate breaking changes could require refactoring session options and document translation layers upon upgrading.
  Mitigation: Pin dependency versions in the lock artifact and encapsulate protocol conversions at the language server boundary.
  Owner: Engineering Team
- Incompatibilities between internal file system representations and external URI encoding schemes could lead to document resolution failures.
  Mitigation: Centralize path-to-URI conversion in tested adapter functions that log actionable diagnostics upon conversion failure.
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
- Ensure all protocol boundary handlers isolate lsp_types structures from internal core compiler data models by implementing explicit bidirectional conversions.
- Verify that path normalization and URI decoding handle edge cases across different host operating systems prior to dispatching responses to editor clients.

## Continuation Context

Verify commands:

- Discover and run the project's compilation check task to verify that all lsp_types references and trait implementations resolve without errors.
- Discover and run the repository's automated test suite to confirm that session configuration and document range conversions pass all protocol verification tests.
- Discover and execute the project's static analysis and linting verification tasks to ensure compliance with workspace type standards.

Accept when:

- The project compiles cleanly with all lsp_types data structures and URI conversions resolving without type errors.
- Automated unit and integration test suites for session options and document ranges execute successfully.
- All protocol translation modules correctly serialize and deserialize protocol messages in conformance with expected editor formats.

## Enforcement

- Verified by: Continuous integration pipelines executing compilation, static analysis, and automated test checks on every pull request.
- Verified by: Peer code reviews verifying that protocol data structures adhere to lsp_types without introducing redundant custom abstractions.
- Violation handling: Pull requests introducing duplicate protocol types or bypassing lsp_types::Uri will fail review and automated checks, blocking merge until remediated.
- Exception process: Exceptions require documented justification demonstrating why a specialized protocol extension or alternative representation is strictly required, approved by the architecture maintainers.
