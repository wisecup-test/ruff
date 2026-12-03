---
version: 2
name: f487f146-ee48-48a2-8bb7-ab3728e68d0e-ruff-db-vendored-internal-module-adoption-for-vendored-asset-resolution-module-resolution-routines-querying-vendored-standard
description: "ruff_db::vendored Internal Module Adoption for Vendored Asset Resolution: Module Resolution Routines Querying Vendored Standard"
metadata:
  actual:
    adr_id: f487f146-ee48-48a2-8bb7-ab3728e68d0e
    status: accepted
    candidate_group_id: 16b753c5-109b-4f9a-9148-5ed592c4c3e6
    evidence:
      source: deep
  scope:
    root: crates/ty_module_resolver
    paths:
      - src/**
---

# ruff_db::vendored Internal Module Adoption for Vendored Asset Resolution: Module Resolution Routines Querying Vendored Standard

Date: 2025-05-18
Deciders: Detection Pipeline (automated)

## Scope Paths

Root: `crates/ty_module_resolver`

Applies to:
- `src/**`

## Context

- Static analysis and type checking require accurate knowledge of standard library modules and typeshed stubs across multiple runtime configurations.
- Coupling module resolution directly to local host directory trees makes analysis non-deterministic, environment-dependent, and difficult to test across environments.
- The workspace introduces the internal module ruff_db::vendored to encapsulate vendored assets within virtual filesystem representations including VendoredFileSystem and VendoredPath.

## Problem Statement

Module resolution subsystems require hermetic and uniform access to vendored standard library stubs and version metadata without relying on arbitrary host filesystem layouts, live interpreter environments, or unmanaged directory structures. Direct host filesystem queries create portability hurdles, hinder incremental database memoization, and introduce environmental non-determinism during resolution.

## Decision

- **R-F487F146-001** MUST: All module resolution routines querying vendored standard library assets MUST resolve paths through ruff_db::vendored abstractions rather than reading host filesystem paths directly.

## Policy Block

In scope:

- Module resolution, stub discovery, and version checking workflows accessing vendored standard library definitions.
- Internal compiler and type checking crates operating on embedded typeshed structures.

Out of scope:

- User project workspace file resolution where host filesystem access abstractions are mandated.
- External package distribution resolution originating outside vendored stub boundaries.

Exceptions:

- **EXC-20-001** Isolated unit tests load fixture files directly from disk for sanity testing of raw file contents.
  Approval: Crate maintainer review
  Documentation: Documented inline with test attributes explaining why the abstraction is bypassed.

## Rationale

- Evidence across module resolution components demonstrates systematic usage of ruff_db::vendored::VendoredFileSystem and ruff_db::vendored::VendoredPath to insulate resolution logic from the physical host filesystem.
- Abstracting vendored assets behind dedicated interfaces enables integration with query databases, in-memory caching, and multi-version stub navigation.
- Encapsulating stub discovery inside virtual path types prevents path traversal ambiguities and ensures consistent resolution behavior across diverse runtime configurations.

## Consequences

Positive:

- Enables deterministic and hermetic module resolution without requiring local interpreter installations or host path assumptions.
- Facilitates seamless integration with incremental computation and query database frameworks by operating on virtual filesystem handles.
- Encourages comprehensive unit and snapshot testing by providing in-memory access to vendored stub hierarchies.

Negative:

- Requires path conversion adapters between host system paths and vendored path types when translating external search paths.
- Introduces additional indirection layers when inspecting or traversing raw vendored asset directories.

## Alternatives

- Direct host filesystem traversal for vendored stub resolution (rejected)
  Rejected because: Couples the resolver to the physical filesystem layout, breaks hermeticity, and slows down resolution through repetitive disk operations.
  When valid: Simple single-file utilities with no requirement for deterministic or incremental analysis.
- Monolithic in-memory string map embedding all stub file contents (rejected)
  Rejected because: Excessively increases binary memory footprint and eliminates incremental lazy loading of individual stub modules.
  When valid: Trivial runtime environments with a small fixed set of stub files.

## Risks

- Divergence between vendored stub contents and the version metadata definitions.
  Mitigation: Automated consistency tests verify that every stub module present in the vendored filesystem matches parsed version ranges.
  Owner: Type system engineering team
- Performance overhead from path abstraction translation layers during hot resolution loops.
  Mitigation: Use lightweight virtual path wrappers and memoized database queries for resolved module identities.
  Owner: Performance engineering team

## Implementation Notes

- DISCOVERY POLICY (MANDATORY): This ADR omits all tool names, file names, commands, package managers, and version numbers. The consumer MUST derive them from the project repository.

LOCK-VERSION GROUNDING (MANDATORY) — before writing code that uses a versioned library, execute in order:
1. Find the dependency manifest in the repo. It declares ranges, not installed versions.
2. Identify the build tool from the manifest.
3. Inspect the repository lock or resolution artifact to determine the exact resolved version. This artifact is authoritative; build-tool output only verifies the active environment matches it.
4. Look up the official documentation, changelog, or public API reference for that exact version. Do not use training-data recall — fetch or search the public internet for version-specific docs.
5. Confirm every API, class, or function you will call exists in that exact version's documentation before using it.
6. For version-sensitive behavior, re-run steps 3-5 per dependency at point of use.
- Locate the internal module definitions for ruff_db::vendored and observe the public contracts exposed by VendoredFileSystem and VendoredPath before integrating resolution logic.
- When querying stub existence across target configurations, parse version records into domain structures before querying module resolution paths.

## Continuation Context

Verify commands:

- Discover and execute the repository test runner targeting the module resolver test suite.
- Discover and run the project static analysis and linting verification scripts.

Accept when:

- All unit and snapshot test suites for module resolution and vendored stub lookups execute and pass successfully.
- No unapproved direct host filesystem interactions are detected within vendored stub resolution paths.

## Enforcement

- Verified by: Automated continuous integration test suites verifying vendored stub resolution behavior.
- Verified by: Automated linter rules checking for disallowed direct filesystem access methods in production resolution crates.
- Verified by: Peer code review for all pull requests modifying module resolution boundaries.
- Violation handling: Continuous integration failures reject pull requests introducing unauthorized direct host filesystem operations.
- Violation handling: Reviewers block merges that bypass ruff_db::vendored abstractions without documented justification.
- Exception process: Exceptions for direct filesystem fixture reading require explicit test attribute annotations and approval from crate owners.
