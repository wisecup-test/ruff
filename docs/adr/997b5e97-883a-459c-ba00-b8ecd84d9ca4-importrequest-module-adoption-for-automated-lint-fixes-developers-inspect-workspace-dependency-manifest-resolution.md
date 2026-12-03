---
version: 2
name: 997b5e97-883a-459c-ba00-b8ecd84d9ca4-importrequest-module-adoption-for-automated-lint-fixes-developers-inspect-workspace-dependency-manifest-resolution
description: "ImportRequest Module Adoption for Automated Lint Fixes: Developers Inspect Workspace Dependency Manifest Resolution"
metadata:
  actual:
    adr_id: 997b5e97-883a-459c-ba00-b8ecd84d9ca4
    status: accepted
    candidate_group_id: 8116a140-1ce0-4812-bac9-b3577b126ee1
    evidence:
      source: deep
  scope:
    root: crates/ruff_linter
    paths:
      - src/rules/**
---

# ImportRequest Module Adoption for Automated Lint Fixes: Developers Inspect Workspace Dependency Manifest Resolution

Date: 2025-02-18
Deciders: Detection Pipeline (automated)

## Scope Paths

Root: `crates/ruff_linter`

Applies to:
- `src/rules/**`

## Context

- Rule implementations in the linter perform semantic analysis and frequently generate automated fixes that introduce references to symbols outside the current scope.
- Introducing new symbols into analyzed source files requires adding module-level imports without corrupting existing code formatting or creating duplicate statements.
- Across rule modules, implementations consistently invoke ImportRequest in conjunction with Checker to declare required symbol imports rather than mutating text buffers directly.

## Problem Statement

Automated fixes produced by lint rules often require new module imports or external symbols. Constructing import statements directly within individual rules causes duplicate imports, malformed file headers, syntax errors, and conflicts across simultaneously applied fixes.

## Decision

- **R-997B5E97-001** MUST: Developers MUST inspect the workspace dependency manifest and resolution artifact to resolve the authoritative locked dependency versions before authoring or modifying rules.

## Policy Block

In scope:

- All linter rule implementations that produce automated fixes introducing external module or symbol references.
- Subsystem components responsible for resolving and scheduling AST and text transformations.

Out of scope:

- Linter rules that provide diagnostics without automated code modifications.
- Fix implementations modifying code within existing scopes that do not require external import declarations.

## Rationale

- Evidence across twenty-seven rule implementations demonstrates consistent reliance on ImportRequest rather than raw source edits.
- Centralizing import resolution via Checker and ImportRequest guarantees that duplicate imports are coalesced and placed according to module syntax rules.
- Decoupling diagnostic detection from import placement reduces rule complexity and prevents contradictory text edits across different rules.

## Consequences

Positive:

- Eliminates duplicate import injections when multiple diagnostic fixes apply to the same module.
- Guarantees proper import placement, sorting, and aliasing consistent with project configuration.
- Separates lint rule diagnostic logic from AST mutation and import resolution mechanics.

Negative:

- Rule developers must learn and adhere to the ImportRequest data structures and lifecycle.
- Complex fix logic is bound to the importer subsystem semantics rather than simple string templating.

## Alternatives

- Direct AST and source text insertion of import declarations within individual rule implementations (rejected)
  Rejected because: Causes duplicated import statements, ignores module-level organization conventions, and creates conflicting edit boundaries between multiple rules.
  When valid: Only viable in single-pass scripts that operate without structured checker context or consolidated fix engines.
- Post-processing import cleanup passes decoupled from the initial lint fix emission (rejected)
  Rejected because: Increases computational overhead by requiring multiple parsing passes and risks incomplete fix applications when unreferenced imports remain.
  When valid: Useful in standalone whole-project formatters where individual rule context is unavailable.

## Risks

- Importer resolution failures or edge cases in deeply nested or shadowed scopes could prevent valid fixes from applying.
  Mitigation: Provide comprehensive test harnesses validating automated fixes with various pre-existing import structures.
  Owner: engineering team
- Breaking changes to the internal ImportRequest interface require coordinated updates across dozens of rule definitions.
  Mitigation: Maintain rigorous unit testing of the importer module independently of individual rule logic.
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
- Rule authors should query the active semantic model to determine if a symbol or module is already imported prior to dispatching an ImportRequest.
- Pass qualified symbol paths into ImportRequest to allow the importer subsystem to handle aliasing and binding conventions uniformly.

## Continuation Context

Verify commands:

- Execute the project test runner across rule suites to verify import injection and fix behaviors.
- Run the repository static analysis and format check tasks to ensure rule implementations conform to workspace standards.

Accept when:

- All automated test suites for lint rules modifying imports execute cleanly without diagnostic regressions.
- Every fix introducing external symbols resolves imports via ImportRequest without duplicate or mislocated import statements.
- Static analysis confirms zero direct text manipulations or raw import string injections across rule implementations.

## Enforcement

- Verified by: Automated pull request validation test runs covering lint fix application and round-trip parsing.
- Verified by: Peer review of rule pull requests to confirm import mutations utilize ImportRequest.
- Violation handling: Pull requests introducing manual import text injections or bypassing ImportRequest will fail review and must be refactored before merging.
- Exception process: Exceptions must be requested through an architectural review issue detailing why structured import generation is insufficient for the targeted fix.
- Exception process: Approval requires consensus from core linter subsystem maintainers.
