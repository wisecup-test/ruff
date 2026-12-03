---
version: 2
name: e07d5c0c-c8a6-47c0-8d8c-022eb47604e5-adoption-of-ty-project-projectdatabase-for-request-state-querying-consumers-inspect-workspace-dependency-resolution-artifact
description: "Adoption of ty_project::ProjectDatabase for Request State Querying: Consumers Inspect Workspace Dependency Resolution Artifact"
metadata:
  actual:
    adr_id: e07d5c0c-c8a6-47c0-8d8c-022eb47604e5
    status: accepted
    candidate_group_id: 25c5f4f7-c45f-413a-80b5-f3268d28e485
    evidence:
      source: deep
  scope:
    root: crates/ty_server
    paths:
      - src/server/api/requests/**
---

# Adoption of ty_project::ProjectDatabase for Request State Querying: Consumers Inspect Workspace Dependency Resolution Artifact

Date: 2025-05-18
Deciders: Detection Pipeline (automated)

## Scope Paths

Root: `crates/ty_server`

Applies to:
- `src/server/api/requests/**`

## Context

- Language server request handling requires accessing unified, synchronized project metadata, source files, and syntax structures across diverse query endpoints.
- Direct disk access or decoupled caching across individual request handlers introduces state drift and duplicate indexing overhead.
- The codebase establishes ty_project::ProjectDatabase as the shared query database interface for server API request evaluations.

## Problem Statement

Language server requests require access to consistent semantic representations of project files without incurring redundant parsing or risking state inconsistency across disparate API handlers.

## Decision

- **R-E07D5C0C-001** MUST: Consumers MUST inspect the workspace dependency resolution artifact to verify that the active environment matches the exact resolved dependency version prior to using project database interfaces.

## Policy Block

In scope:

- Language server API request handlers servicing incoming client queries.
- Modules requiring read or query access to workspace project definitions and source files.

Out of scope:

- Low-level serialization utilities operating independently of workspace context.
- Standalone utilities that do not participate in language server protocol request dispatching.

## Rationale

- Static analysis indicates shared reliance on ty_project::ProjectDatabase across server request modules handling completion and inlay hint operations.
- Centralizing query resolution behind ty_project::ProjectDatabase guarantees snapshot isolation and deterministic response generation.
- Eliminating ad-hoc file querying within individual request handlers prevents synchronization divergence during concurrent workspace edits.

## Consequences

Positive:

- Ensures uniform project data resolution across all request endpoints.
- Enables memoized and incremental query evaluation across the server subsystem.
- Decouples request protocol translation from underlying source representation and caching logic.

Negative:

- Couples request handler implementations to the API surface of ty_project::ProjectDatabase.
- Requires mock or test implementations of the project database when authoring unit tests for individual request endpoints.

## Alternatives

- Independent file parsing and state extraction per request handler (rejected)
  Rejected because: Causes duplicate memory allocations, redundant parsing computations, and state desynchronization across endpoints.
  When valid: Single-file command-line tools without ongoing server lifecycles or caching requirements.
- Direct file system reads with process-global shared mutable caches (rejected)
  Rejected because: Lacks transactional snapshot boundaries, increasing concurrency complexity and race conditions during file mutations.
  When valid: Stateless services processing isolated non-hierarchical documents.

## Risks

- Performance degradation if request handlers execute expensive, non-memoized database queries during high-frequency events.
  Mitigation: Design database query functions with strict incremental memoization and profile query duration across request paths.
  Owner: Engineering Team
- Database interface evolution breaking multiple request handler implementations simultaneously.
  Mitigation: Expose high-level domain query methods on ty_project::ProjectDatabase rather than leaking internal database tables.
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
- Pass immutable references to ty_project::ProjectDatabase into request dispatch contexts rather than creating local database instances.
- Structure query helper methods to accept database reference parameters and return borrowed projections whenever possible.

## Continuation Context

Verify commands:

- Discover the workspace static analysis and test validation suite from repository configuration and execute all checks.
- Search request handling modules to verify that all project state queries reference ty_project::ProjectDatabase and that no raw file system reads are invoked.

Accept when:

- All request handling modules compile and pass automated test suites using ty_project::ProjectDatabase.
- Static inspection confirms no direct file system access or external state duplication occurs within request handlers.

## Enforcement

- Verified by: Automated continuous integration checks executing workspace compilation and test suites.
- Verified by: Peer code review verifying adherence to project database querying conventions.
- Violation handling: Pull requests bypassing ty_project::ProjectDatabase in request handlers will fail code review and be blocked from merging.
- Exception process: Exceptions require documented justification demonstrating why an isolated subsystem cannot interact with the project database, subject to architectural approval.
