---
version: 2
name: ab1e8d8a-2236-488d-96ee-768cf9573cc9-domain-value-range-tracking-with-toml-spanned-domain-entities-requiring-source-location-attribution
description: "Domain Value Range Tracking with toml::Spanned: Domain Entities Requiring Source Location Attribution"
metadata:
  actual:
    adr_id: ab1e8d8a-2236-488d-96ee-768cf9573cc9
    status: accepted
    candidate_group_id: 118579ec-5cb2-4480-b40a-2f7f3277b704
    evidence:
      source: deep
  scope:
    root: crates/ruff_ranged_value
    paths:
      - src/**
---

# Domain Value Range Tracking with toml::Spanned: Domain Entities Requiring Source Location Attribution

Date: 2025-05-18
Deciders: Detection Pipeline (automated)

## Scope Paths

Root: `crates/ruff_ranged_value`

Applies to:
- `src/**`

## Context

- Domain models representing configuration values require precise source code span tracking to provide diagnostic feedback and contextual reporting.
- Standard deserialized domain representations drop token offsets and byte ranges during data model parsing unless explicitly preserved.
- Wrapping configuration values with toml::Spanned enables domain data structures to retain source location metadata without sacrificing serialization or cloning capabilities.
- Public contracts require mechanisms to construct spanned values, check execution modes, and inspect or transform data structures with or without span annotations.

## Problem Statement

Configuration-driven domain modeling frequently loses source span metadata during data deserialization, preventing downstream consumers from attributing configuration values back to their exact source locations. Domain entities need a consistent mechanism to preserve source range spans while maintaining compatibility with standard derivation traits like Clone and serde::Serialize alongside explicit contracts to retrieve or strip source span metadata.

## Decision

- **R-AB1E8D8A-001** MUST: Domain entities requiring source location attribution MUST encapsulate configuration values within toml::Spanned wrappers to preserve byte offsets alongside the underlying payload.

## Policy Block

In scope:

- Domain value representations and configuration data structures requiring source span provenance.
- Domain entities exposed through public APIs requiring serialization support.

Out of scope:

- Ephemeral in-memory computational states that do not originate from parsed configuration inputs.
- Internal utility data structures that do not require source location attribution.

## Rationale

- Preserving source spans through toml::Spanned enables accurate diagnostic generation without requiring secondary lookups into raw source text buffers.
- Deriving Clone and serde::Serialize on ranged value types maintains compatibility with data pipelines and export mechanisms across architectural layers.
- Providing explicit public contracts like new and without_spans creates clean boundaries between span-aware diagnostics and span-agnostic business logic execution.

## Consequences

Positive:

- Accurate source byte offset tracking is retained across domain model transformations.
- Interoperability with serialization frameworks is preserved through standardized derive implementations.
- Consumers can transition between spanned representations and stripped representations through clear public contracts.

Negative:

- Memory overhead increases because each wrapped domain value stores auxiliary span metadata.
- Domain models become coupled to the toml::Spanned data container.
- Additional abstraction layers are required to unwrap inner values when span metadata is not needed.

## Alternatives

- Manual Byte Offset Tuple Tracking (rejected)
  Rejected because: Custom span tracking tuples require bespoke serialization logic and increase maintenance overhead compared to adopting standardized toml::Spanned containers.
  When valid: Valid when domain modeling must remain completely decoupled from external configuration parsing formats.
- Sidecar Source Map Tables (rejected)
  Rejected because: Storing spans in external lookup tables requires coordinating synchronization between domain entities and sidecar tables across data transformations.
  When valid: Valid when domain entities must be strictly lightweight and span lookups are rare.

## Risks

- Inadvertent stripping of spans through transformation methods before diagnostics are fully evaluated.
  Mitigation: Enforce compiler-checked workflows where diagnostic reporting stages consume spanned wrappers prior to span removal.
  Owner: Engineering Team
- Serialization discrepancies when downstream systems expect plain unwrapped values rather than spanned structures.
  Mitigation: Expose explicit conversion methods like without_spans for consumers requiring clean raw payloads.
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
- Implement ranged wrapper structures with public constructors and provide standard conversion traits to allow seamless extraction of the inner value.
- Ensure derived traits such as Clone and serde::Serialize are applied consistently across all wrapper variants.

## Continuation Context

Verify commands:

- Discover the workspace build tool from the project manifest and execute the test suite covering domain modeling and ranged value transformations.
- Discover the configured static analysis and linting tools from the repository configuration and verify that all ranged domain value types adhere to derive and public API contracts.

Accept when:

- All unit and integration tests verifying domain model instantiation, serialization, and span stripping pass without error.
- Static analysis and type verification confirm that ranged domain entities implement required derivation contracts and expose expected public API methods.

## Enforcement

- Verified by: Automated test suite execution in continuous integration verifying ranged value contracts.
- Verified by: Code review validation ensuring domain entities preserve spans using toml::Spanned wrappers.
- Violation handling: Pull requests omitting required span tracking or derive contracts on domain models will be blocked during code review.
- Violation handling: Static analysis and test failures will prevent automated merging of non-compliant domain structures.
- Exception process: Exceptions must be documented in an architectural exception ticket approved by project maintainers when domain models do not originate from parsed configurations.
