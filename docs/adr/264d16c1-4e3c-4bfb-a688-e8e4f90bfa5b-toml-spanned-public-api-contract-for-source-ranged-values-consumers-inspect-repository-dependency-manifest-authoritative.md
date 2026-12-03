---
version: 2
name: 264d16c1-4e3c-4bfb-a688-e8e4f90bfa5b-toml-spanned-public-api-contract-for-source-ranged-values-consumers-inspect-repository-dependency-manifest-authoritative
description: "toml::Spanned Public API Contract for Source-Ranged Values: Consumers Inspect Repository Dependency Manifest Authoritative"
metadata:
  actual:
    adr_id: 264d16c1-4e3c-4bfb-a688-e8e4f90bfa5b
    status: accepted
    candidate_group_id: bf90b058-fda8-499c-8d3b-4418bb9d54cb
    evidence:
      source: deep
  scope:
    root: crates/ruff_ranged_value
    paths:
      - src/**
---

# toml::Spanned Public API Contract for Source-Ranged Values: Consumers Inspect Repository Dependency Manifest Authoritative

Date: 2025-05-15
Deciders: Detection Pipeline (automated)

## Scope Paths

Root: `crates/ruff_ranged_value`

Applies to:
- `src/**`

## Context

- Configuration models require exact source span retention to pinpoint syntactical origin during static analysis diagnostics.
- External integration boundaries and public serialization formats require standard representations unencumbered by parser-specific span metadata.
- Source provenance differentiates file-based configuration entities from command-line overrides while maintaining unified value contracts.
- Encapsulating span wrappers behind explicit public accessor methods allows downstream consumers to query provenance without directly depending on underlying span representation details.

## Problem Statement

Exposing parser-specific span types directly in external API contracts couples downstream consumers to parser metadata structures and complicates serialization. When configuration values originate from diverse sources such as disk files or command-line overrides, public contracts must preserve location provenance for diagnostics while presenting clean data representations for evaluation, comparison, and serialization.

## Decision

- **R-264D16C1-001** MUST: Consumers MUST inspect the repository dependency manifest and authoritative lock artifact to resolve the exact locked version of the external parsing library before consuming or exposing its span types.

## Policy Block

In scope:

- Public data structures and configuration models that track source locations alongside parsed values
- Internal crates exposing syntax or configuration contracts requiring source provenance

Out of scope:

- Internal parser-private abstract syntax tree nodes that never cross public crate boundaries
- Ephemeral in-memory data structures with no source file or command-line provenance

## Rationale

- Wrapping toml::Spanned within dedicated contract types isolates consumers from third-party parsing library internals while retaining accurate span data for diagnostic reporting.
- Providing explicit without_spans methods allows serializing and comparing underlying values without interference from spatial offset metadata.
- Exposing is_cli and file origin methods establishes explicit provenance semantics, enabling diagnostic formatters to distinguish command-line overrides from persistent configuration files.
- Implementing standard serialization and cloning derives ensures interoperability with external serialization pipelines without custom boilerplate.

## Consequences

Positive:

- Decouples public API consumers from third-party parsing library representation changes.
- Preserves full diagnostic source tracking capability across workspace crate boundaries.
- Enables seamless payload serialization by providing clean mechanisms to strip spatial span metadata.

Negative:

- Introduces wrapper allocation overhead and boilerplate across public contract boundaries.
- Requires maintaining parallel accessor methods to traverse between spanned and unspanned representations.

## Alternatives

- Direct exposure of raw toml::Spanned structures across all public APIs (rejected)
  Rejected because: Direct exposure tightly couples external callers to the third-party parsing library and pollutes serialization output with span metadata.
  When valid: Internal parsing modules where caller and callee reside in the same compilation unit.
- Stripping span metadata immediately upon parsing and storing only bare values (rejected)
  Rejected because: Discarding spans prevents accurate source attribution and high-fidelity error reporting during subsequent analysis passes.
  When valid: Scenarios where diagnostics do not require source coordinates or line numbers.

## Risks

- Performance overhead from wrapping and cloning spanned values across complex configuration hierarchies
  Mitigation: Utilize reference sharing with std::sync::Arc and lazy unwrapping via without_spans only at serialization boundaries
  Owner: engineering team
- Inconsistent provenance attribution if origin flags like is_cli or file are misconfigured at construction
  Mitigation: Enforce contract creation through structured constructors like new that mandate provenance parameters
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
- Construct ranged value instances exclusively through public constructors like new, passing explicit provenance indicators to identify whether the value originated from a file or command line invocation.
- When emitting serialized payloads or comparing values across boundary interfaces, invoke without_spans to obtain unencumbered representations.

## Continuation Context

Verify commands:

- Discover the workspace build and test execution script from repository metadata and execute the test suite for contract crates.
- Discover and run the workspace linter and static verification commands to ensure no raw parser span types leak across public API surfaces.

Accept when:

- All unit and integration tests exercising ranged value constructors, provenance flags, and span stripping pass without error.
- Public API verification confirms no unencapsulated parser span structures are exported in public crate interfaces.

## Enforcement

- Verified by: Continuous integration test suites and static analysis passes
- Verified by: Automated public API surface boundary checks during code review
- Violation handling: Build failure in continuous integration pipelines on API boundary check or type check failures
- Violation handling: Rejection of pull requests that expose raw parser span types or bypass provenance tracking constructors
- Exception process: Architectural review and written approval by workspace maintainers documenting why raw parser spans or custom provenance bypass is required
