---
version: 2
name: fd913246-34c9-4fc0-bafe-00e4c70c58f1-ruff-dev-generate-all-mode-artifact-synchronization-testing-generator-modules-within-developer-tooling-module
description: "ruff_dev generate_all::Mode Artifact Synchronization Testing: Generator Modules Within Developer Tooling Module"
metadata:
  actual:
    adr_id: fd913246-34c9-4fc0-bafe-00e4c70c58f1
    status: accepted
    candidate_group_id: 4bddd7df-b7a9-4028-b023-70d39cb040f1
    evidence:
      source: deep
  scope:
    root: crates/ruff_dev
    paths:
      - src/**
---

# ruff_dev generate_all::Mode Artifact Synchronization Testing: Generator Modules Within Developer Tooling Module

Date: 2025-05-18
Deciders: Detection Pipeline (automated)

## Scope Paths

Root: `crates/ruff_dev`

Applies to:
- `src/**`

## Context

- The repository maintains derived artifacts including schema definitions, command-line references, and configuration documentation generated directly from internal data structures.
- Manual regeneration workflows risk repository state drifting out of synchronization when internal definitions change without corresponding updates to derived artifacts.
- Colocating verification within standard test compilation boundaries enables continuous verification of artifact freshness across development environments and automated pipelines.

## Problem Statement

Derived repository artifacts such as configuration documentation, schema specifications, and command-line interfaces drift when source code definitions evolve without corresponding updates to generated files. Relying on manual developer discipline or separate verification scripts leads to undetected divergence between code behavior and checked-in reference artifacts.

## Decision

- **R-FD913246-001** MUST: Generator modules within the developer tooling module MUST implement unit test suites under conditional test compilation that invoke generation entry points using Mode::Check wrapped in Args to verify that generated files match repository state.

## Policy Block

In scope:

- Developer tooling modules responsible for generating documentation, schemas, or CLI reference artifacts.
- Unit test suites colocated within artifact generator modules.

Out of scope:

- Production runtime modules that do not generate derived repository artifacts.
- External documentation assets managed entirely outside the repository source code.

## Rationale

- Evidence across generator modules demonstrates uniform reliance on Mode::Check within conditional test modules to catch stale derived files before integration.
- Executing generator checks inside standard unit test modules leverages existing test orchestration without requiring dedicated pipeline stages or custom external scripts.
- Providing environment-driven write mode toggling allows developers to update all affected artifacts through the same entry points used for verification.

## Consequences

Positive:

- Guarantees that repository documentation, schemas, and reference materials stay synchronized with source code definitions.
- Integrates drift detection directly into standard test execution without introducing external tooling dependencies.
- Provides a standardized mechanism to regenerate outdated artifacts through the same entry points used for verification.

Negative:

- Increases local test execution time by computing and comparing artifact buffers during unit testing.
- Requires test execution environments to possess read access to target artifact locations across the repository workspace.

## Alternatives

- Dedicated external verification scripts executed exclusively in continuous integration pipelines (rejected)
  Rejected because: External scripts separate drift detection from local test workflows, allowing developers to introduce drift that is only detected late in integration pipelines.
  When valid: When generation requires heavyweight external service dependencies unavailable in local development environments.
- Dynamic runtime generation of documentation and schemas without checked-in repository artifacts (rejected)
  Rejected because: Omitting checked-in artifacts prevents documentation inspection during code reviews and complicates distribution in environments requiring static schema assets.
  When valid: When artifacts are ephemeral and never published or inspected as source assets.

## Risks

- Developers unaware of the environment toggle may struggle to update out-of-date artifacts when test checks fail.
  Mitigation: Ensure error messages produced in check mode explicitly state which environment variable toggles write mode for automatic regeneration.
  Owner: Engineering Team
- Input and output latency during test execution caused by reading and comparing large generated schemas and documentation files.
  Mitigation: Limit disk operations to in-memory comparisons against existing file buffers without unnecessary re-indexing.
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
- Expose a main function accepting Args containing Mode in each generator module so both check and write modes execute identical transformation code paths.
- Condition write-mode switching on specific environment variables within each test function so standard test runs always perform non-mutating checks.

## Continuation Context

Verify commands:

- Discover the workspace test runner and execute all unit tests located within the developer tooling package.
- Run the project test suite targeting generator modules to verify that all checked-in artifacts pass synchronization checks.

Accept when:

- All generator unit test functions execute in check mode and return successful Result statuses.
- No uncommitted modifications or diffs to generated artifacts exist following test execution.

## Enforcement

- Verified by: Automated unit test runs during continuous integration workflows.
- Verified by: Pull request code reviews checking for the presence of check-mode tests in new generator modules.
- Violation handling: Continuous integration failure when any generator unit test detects out-of-sync artifacts.
- Violation handling: Pull request rejection if generator modules lack corresponding unit tests asserting artifact freshness.
- Exception process: Temporary exceptions require written justification approved by repository maintainers with a tracking issue to update the affected generator module.
