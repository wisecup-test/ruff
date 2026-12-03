---
version: 2
name: 057f7cc5-7823-407e-9d29-f735228d5b1f-adoption-of-rayon-threadpoolbuilder-for-explicit-thread-pool-configuration-multithreaded-execution-harnesses-configure-contexts-explicit
description: "Adoption of Rayon ThreadPoolBuilder for Explicit Thread Pool Configuration: Multithreaded Execution Harnesses Configure Contexts Explicit"
metadata:
  actual:
    adr_id: 057f7cc5-7823-407e-9d29-f735228d5b1f
    status: accepted
    candidate_group_id: 7e3b0191-13a4-4548-ab7b-c1a8f5908acd
    evidence:
      source: deep
  scope:
    root: crates/ruff_benchmark
    paths:
      - benches/**
---

# Adoption of Rayon ThreadPoolBuilder for Explicit Thread Pool Configuration: Multithreaded Execution Harnesses Configure Contexts Explicit

Date: 2025-02-14
Deciders: Detection Pipeline (automated)

## Scope Paths

Root: `crates/ruff_benchmark`

Applies to:
- `benches/**`

## Context

- Concurrent benchmark workloads require deterministic execution environments to ensure reproducible timing and diagnostic measurements
- Default runtime parallelism initializes shared global thread pools that can create contention or non-deterministic thread scheduling across concurrent runs
- Static analysis of benchmark suites identifies explicit integration of parallel task execution libraries to manage thread pool parameters

## Problem Statement

Uncontrolled global thread pool concurrency can produce non-deterministic timing artifacts, shared thread pool contention, and unpredictable diagnostic results across parallel workloads. A structured approach is required to isolate and configure thread execution pools specifically for benchmark evaluation harnesses.

## Decision

- **R-057F7CC5-001** MUST: Multithreaded execution harnesses MUST configure execution contexts using explicit rayon::ThreadPoolBuilder instances rather than relying on unconfigured global thread pool initialization.

## Policy Block

In scope:

- Execution harnesses, benchmark suites, and performance profiling modules executing concurrent or parallel workloads

Out of scope:

- Synchronous utility routines and single-threaded execution tasks without concurrency requirements

## Rationale

- Configuring explicit thread pools through rayon::ThreadPoolBuilder isolates worker threads from global runtime state, ensuring reproducible benchmark execution
- IR evidence confirms adoption of rayon::ThreadPoolBuilder across multiple performance measurement modules
- Explicit thread pool construction prevents thread pool resource contention across independent test invocations

## Consequences

Positive:

- Provides isolated and configurable thread pools tailored to specific performance measurement workloads
- Prevents race conditions and unintended interference with global runtime concurrency state
- Enables fine-grained tuning of worker thread counts for performance analysis

Negative:

- Requires explicit thread pool lifecycle management and initialization setup in test harnesses
- Introduces initial execution overhead during thread pool construction

## Alternatives

- Relying on the default unconfigured global parallel thread pool (rejected)
  Rejected because: Global thread pool settings cannot be safely customized per benchmark workload and risk interference across concurrent tasks
  When valid: Valid only in simple scripts or tools where global default thread scheduling has zero measurement impact
- Manual thread spawning and operating system thread management (rejected)
  Rejected because: Manual thread management introduces significant synchronization complexity and lacks work-stealing scheduling capabilities
  When valid: Valid when low-level operating system thread affinity or specific thread primitives are strictly mandatory

## Risks

- Excessive thread pool instantiation overhead if pools are recreated repeatedly inside measured loops
  Mitigation: Instantiate and configure thread pools outside measured timing blocks during test harness initialization
  Owner: engineering team
- Thread oversubscription if configured worker counts exceed host system logical processor availability
  Mitigation: Query host concurrency capacity or use conservative default worker limits in pool configuration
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
- Construct rayon::ThreadPoolBuilder instances during harness setup and reuse the created pool across benchmark iterations
- Ensure parallel iterations invoke execution through the scoped thread pool runner methods to keep tasks contained within configured worker boundaries

## Continuation Context

Verify commands:

- Discover the workspace build tool and execute the benchmark test harness to verify thread pool initialization succeeds without panics
- Execute repository static analysis and linting checks defined in workspace manifests to validate thread pool usage conforms to concurrency guidelines

Accept when:

- Benchmark and concurrency test suites run to completion with explicit thread pool initialization passing all assertions
- Repository static checks and build routines pass cleanly with zero compiler warnings or thread pool construction errors

## Enforcement

- Verified by: Continuous integration automated check pipelines executing benchmark and test suites
- Verified by: Peer code review auditing parallel execution constructs and thread pool initialization patterns
- Violation handling: Pull requests introducing unconstrained global parallelism or failing benchmark harnesses are blocked from merging
- Violation handling: Static analysis and test failures flag unconfigured thread pool invocations for remediation
- Exception process: Engineering team review and architectural sign-off required for workloads strictly necessitating global thread pool mutation
