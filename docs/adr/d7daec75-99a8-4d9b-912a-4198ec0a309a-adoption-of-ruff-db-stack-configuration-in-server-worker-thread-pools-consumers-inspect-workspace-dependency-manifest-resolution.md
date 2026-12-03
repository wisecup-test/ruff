---
version: 2
name: d7daec75-99a8-4d9b-912a-4198ec0a309a-adoption-of-ruff-db-stack-configuration-in-server-worker-thread-pools-consumers-inspect-workspace-dependency-manifest-resolution
description: "Adoption of ruff_db Stack Configuration in Server Worker Thread Pools: Consumers Inspect Workspace Dependency Manifest Resolution"
metadata:
  actual:
    adr_id: d7daec75-99a8-4d9b-912a-4198ec0a309a
    status: accepted
    candidate_group_id: 187ca5e6-b652-4999-af7b-dfe0329af780
    evidence:
      source: deep
  scope:
    root: crates/ty_server
    paths:
      - src/server/**
---

# Adoption of ruff_db Stack Configuration in Server Worker Thread Pools: Consumers Inspect Workspace Dependency Manifest Resolution

Date: 2025-05-18
Deciders: Detection Pipeline (automated)

## Scope Paths

Root: `crates/ty_server`

Applies to:
- `src/server/**`

## Context

- Server scheduling and background thread pool infrastructures execute deeply recursive query-based compiler analysis and database passes.
- Default operating system thread stack sizes are non-uniform across deployment targets and risk stack overflow panics during complex semantic evaluations.
- The codebase centralizes required execution stack sizing within ruff_db to align database runtime requirements with scheduler thread spawning.

## Problem Statement

Language server scheduling components and worker thread pools execute deeply recursive compiler queries and AST analyses that fail under operating system default stack sizes; unstandardized thread stack sizing risks platform-dependent stack exhaustion and uncontained thread panics.

## Decision

- **R-D7DAEC75-001** MUST: Consumers MUST inspect the workspace dependency manifest and resolution artifacts to validate compatibility and resolve the exact locked version of shared workspace dependencies before integrating them into scheduling components.

## Policy Block

In scope:

- Server scheduling subsystems and background thread pool components spawning threads for database queries and compiler task execution.

Out of scope:

- Asynchronous event loops and I/O polling tasks that do not spawn dedicated operating system threads.
- Client communication handlers that do not perform recursive database or AST evaluations.

## Rationale

- Adopting ruff_db::STACK_SIZE in worker thread pool builders ensures thread execution capacity matches the recursive call-depth demands of compiler database queries.
- Centralizing stack configuration within ruff_db prevents configuration drift across compiler crates and server scheduling modules.
- Isolating worker thread execution with std::panic::AssertUnwindSafe ensures that worker-level panics or cancellations do not destabilize the primary scheduling dispatcher.

## Consequences

Positive:

- Guarantees uniform and predictable stack memory headroom across all background worker threads handling compiler queries and AST traversals.
- Prevents platform-specific thread stack exhaustion and segmentation faults during deep recursive operations.
- Enforces panic isolation boundaries around worker execution to prevent scheduler state corruption.

Negative:

- Increased resident memory reservation per active worker thread due to explicit and potentially larger stack allocation.
- Introduces an explicit dependency coupling between server scheduling modules and the core database configuration crate.

## Alternatives

- Relying on platform-default thread stack allocations (rejected)
  Rejected because: Operating system default stack allocations vary widely across target platforms and cause stack overflow terminations during deep recursive syntax and database query evaluations.
  When valid: Valid only in lightweight utility tasks with shallow call graphs that do not execute recursive database computations.
- Defining independent stack sizing constants locally within server scheduling modules (rejected)
  Rejected because: Local constant duplication introduces configuration drift between database engine requirements and server execution environments.
  When valid: Valid only when server scheduling components execute completely decoupled from database engine runtimes.

## Risks

- Allocating larger fixed stack sizes across numerous worker threads increases virtual memory consumption in high-concurrency environments.
  Mitigation: Bound maximum pool concurrency using validated non-zero unsigned integer bounds aligned with logical processor availability.
  Owner: engineering team
- Upstream changes to ruff_db::STACK_SIZE may alter server memory profiles without local code modifications in the server crate.
  Mitigation: Run cross-crate regression benchmarks whenever stack configuration constants are updated in the core database module.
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
- Configure worker thread builder instances directly with ruff_db::STACK_SIZE prior to invoking thread spawn operations.
- Wrap worker task execution closures with std::panic::AssertUnwindSafe to maintain unwind safety across thread execution boundaries.

## Continuation Context

Verify commands:

- Discover the workspace verification script from the repository manifest and execute compilation checks for server scheduling modules.
- Discover and run the test harness covering server thread pool scheduling and worker panic containment.

Accept when:

- Worker thread builders configure thread stack allocations using ruff_db::STACK_SIZE during initialization.
- Thread pool scheduling and worker task execution routines compile successfully and pass verification test suites without uncaught panic propagation.

## Enforcement

- Verified by: Automated static analysis and compilation checks verifying that thread spawning routines reference ruff_db::STACK_SIZE.
- Verified by: Peer code review of server scheduling, task dispatch, and worker pool initialization changes.
- Violation handling: Continuous integration rejection of pull requests that introduce unconfigured or ad-hoc thread stack allocations in server worker pools.
- Violation handling: Mandatory remediation to align thread initialization with centralized stack sizing standards prior to merge.
- Exception process: Submit an architectural exception request with profiling data demonstrating that the specialized worker thread does not invoke recursive database queries or deep AST traversals.
