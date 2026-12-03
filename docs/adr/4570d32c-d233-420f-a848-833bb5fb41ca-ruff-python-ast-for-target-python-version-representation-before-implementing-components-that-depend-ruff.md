---
version: 2
name: 4570d32c-d233-420f-a848-833bb5fb41ca-ruff-python-ast-for-target-python-version-representation-before-implementing-components-that-depend-ruff
description: "ruff_python_ast for Target Python Version Representation: Before Implementing Components That Depend Ruff"
metadata:
  actual:
    adr_id: 4570d32c-d233-420f-a848-833bb5fb41ca
    status: accepted
    candidate_group_id: b8451964-9b37-4943-8607-a11a952b9c77
    evidence:
      source: deep
  scope:
    root: crates/ruff_graph
    paths:
      - src/**
---

# ruff_python_ast for Target Python Version Representation: Before Implementing Components That Depend Ruff

Date: 2025-05-18
Deciders: Detection Pipeline (automated)

## Scope Paths

Root: `crates/ruff_graph`

Applies to:
- `src/**`

## Context

- Module graph construction and static analysis configuration require an unambiguous specification of the target Python language level to correctly parse and resolve imports.
- Duplicating language version definitions or maintaining ad-hoc version representations across distinct modules risks semantic drift between syntactic parsing and dependency graph construction.
- The codebase adopts ruff_python_ast as the canonical crate for abstract syntax tree definitions and language version semantics.

## Problem Statement

Independent subsystems responsible for module database indexing and static analysis settings require a consistent contract for specifying the target Python version. Introducing local version enums or disparate configuration models causes divergence in dialect-dependent resolution rules and complicates integration across compiler analysis passes.

## Decision

- **R-4570D32C-001** MUST: Before implementing components that depend on ruff_python_ast, the consumer MUST inspect the repository dependency manifest and lock artifact to determine the exact resolved version and verify that all referenced APIs exist in that version.

## Policy Block

In scope:

- All components responsible for module graph construction, database initialization, and static analysis settings.

Out of scope:

- Utility modules and external formatters that do not perform semantic analysis or version-dependent module resolution.

## Rationale

- Standardizing on ruff_python_ast::PythonVersion ensures uniform version semantics across parsing, module database generation, and analysis settings.
- Utilizing an established workspace module eliminates redundant dialect parsing logic and reduces maintenance overhead across compiler crates.
- Derived trait modeling on configuration structures enables seamless composition with caching and display infrastructure.

## Consequences

Positive:

- Eliminates type conversions and impedance mismatches when passing version configurations to AST analysis routines.
- Guarantees consistent Python version interpretation between database indexing and linting passes.
- Centralizes language evolution updates within a single shared crate.

Negative:

- Introduces an explicit dependency on ruff_python_ast for modules that only require version metadata.
- Breaking changes in ruff_python_ast version enums propagate to module graph and settings interfaces.

## Alternatives

- Defining independent version enumeration types within graph settings and database modules (rejected)
  Rejected because: Creates maintenance duplication and introduces the risk of subtle dialect incompatibilities during cross-crate data flow.
  When valid: Valid only when a module must remain completely decoupled from abstract syntax tree dependencies.
- Passing target versions as raw strings or numeric major-minor pairs across public contracts (rejected)
  Rejected because: Sacrifices type safety and requires redundant validation and parsing at every entry point.
  When valid: Valid only at the outer boundary of external command line interfaces before internal types are constructed.

## Risks

- Coupling graph analysis modules to ruff_python_ast increases crate dependency graph depth.
  Mitigation: Ensure ruff_python_ast maintains minimal transitive dependencies and clean separation of concerns.
  Owner: engineering team
- Upstream modifications to PythonVersion enum variants may trigger widespread interface adjustments across dependent crates.
  Mitigation: Rely on compiler type checking and comprehensive unit testing across module database initialization boundaries to capture breaking changes.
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
- Constructors and settings builders should accept ruff_python_ast::PythonVersion by value or reference according to the established patterns of the database interface.
- Verify that derived traits on settings containers remain compatible with cache key generation and display requirements.

## Continuation Context

Verify commands:

- Discover and execute the repository compilation command to verify type compatibility across crate boundaries.
- Discover and run the project test suite targeting module graph and settings verification.

Accept when:

- All crate dependencies compile cleanly without type mismatch or unresolved symbol errors.
- Unit and integration tests exercising module database construction and analysis settings pass successfully.

## Enforcement

- Verified by: Automated continuous integration build checks verifying type compilation.
- Verified by: Static analysis linting and dependency boundary checks in continuous integration.
- Verified by: Peer code review verifying adherence to canonical data type usage across public APIs.
- Violation handling: Pull requests introducing redundant version types or bypassing ruff_python_ast::PythonVersion must be rejected until updated.
- Exception process: Exceptions must be submitted via architectural review and approved by crate maintainers with documented justification.
