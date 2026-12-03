---
version: 2
name: cd8ff583-812c-497a-b130-81906000f98c-task-scheduling-architecture-via-crate-server-schedule-server-request-processing-background-work-coordinated
description: "Task Scheduling Architecture via crate::server::schedule: Server Request Processing Background Work Coordinated"
metadata:
  actual:
    adr_id: cd8ff583-812c-497a-b130-81906000f98c
    status: accepted
    candidate_group_id: 0748a5fd-5371-481f-9d92-83850a6fdb06
    evidence:
      source: deep
  scope:
    root: crates/ty_server
    paths:
      - src/server/**
---

# Task Scheduling Architecture via crate::server::schedule: Server Request Processing Background Work Coordinated

Date: 2025-05-18
Deciders: Detection Pipeline (automated)

## Scope Paths

Root: `crates/ty_server`

Applies to:
- `src/server/**`

## Context

- The server subsystem coordinates concurrent protocol requests, notifications, and client communication requiring predictable responsiveness without stalling on long-running compute workloads.
- Direct synchronous execution of client requests within the primary event loop risks blocking message reception and degrading protocol interactivity.
- The codebase centralizes execution mechanics within an internal scheduling module, separating event consumption from task dispatch.

## Problem Statement

Processing language protocol messages directly within the primary server loop introduces latency spikes, potential deadlocks, and unpredictable response times when handling computationally heavy tasks. Without a unified scheduling abstraction, request dispatching logic becomes tightly coupled to execution concurrency, complicating error isolation and cooperative cancellation.

## Decision

- **R-CD8FF583-001** MUST: All server request processing and background work MUST be coordinated through the internal task scheduling module via crate::server::schedule::Scheduler and instantiated as crate::server::schedule::Task units to maintain isolation between event ingestion and request execution.

## Policy Block

In scope:

- Server main event loop processing and message routing layers.
- Language server protocol request and notification handler implementations.
- Asynchronous background task coordination within the server process.

Out of scope:

- Synchronous protocol configuration decoding that completes without significant computation.
- Client transport initialization occurring prior to event loop startup.

## Rationale

- Separating event dispatching from task execution via crate::server::schedule::Scheduler protects the main event loop from compute-bound stalls.
- Encapsulating units of work in crate::server::schedule::Task structures establishes uniform interfaces for error capturing, lifecycle telemetry, and cancellation semantics.
- Empirical code patterns confirm that centralizing scheduling prevents fragmented concurrency implementations across individual API endpoints.

## Consequences

Positive:

- Isolates the server event loop from execution latency, ensuring consistent responsiveness to incoming protocol messages.
- Provides structured task boundaries for centralized logging, error containment, and performance monitoring.
- Standardizes the request handling model across all server endpoints via reusable crate::server::schedule::Task definitions.

Negative:

- Adds architectural indirection between request arrival and response generation.
- Requires explicit state management and parameter capture when packaging operations into scheduled tasks.

## Alternatives

- Synchronous in-line request handling in the main event loop (rejected)
  Rejected because: Blocks subsequent message reception during lengthy computations, causing client timeouts and unresponsive protocol interactions.
  When valid: When every server request is guaranteed to complete within sub-millisecond durations.
- Ad-hoc detached thread spawning per request (rejected)
  Rejected because: Lacks central concurrency bounds, leading to resource exhaustion under heavy request bursts and uncoordinated lifecycle tracking.
  When valid: In simple command-line tools without concurrency control requirements.

## Risks

- Tasks capturing stale session references during deferred execution
  Mitigation: Require tasks to acquire scoped session snapshots or pass immutable data models at task creation time.
  Owner: Engineering Team
- Unbounded queue accumulation in the scheduler during peak request bursts
  Mitigation: Implement queue capacity monitoring and task prioritization within the scheduler module.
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
- Examine the scheduler implementation to understand task queueing behaviors, worker concurrency bounds, and cancellation token integration.
- When implementing new API endpoints, decompose handling logic into validation in the router and execution in a dedicated task object.

## Continuation Context

Verify commands:

- Discover and execute the repository compilation check command to verify scheduler type compatibility.
- Discover and run the project test suite covering server routing and task execution modules.

Accept when:

- All server request and notification handlers dispatch execution through crate::server::schedule::Task and crate::server::schedule::Scheduler abstractions.
- Project verification test suite passes without concurrency race conditions or unhandled routing errors.

## Enforcement

- Verified by: Continuous integration test execution and automated static analysis passes.
- Verified by: Peer code review verifying that all newly introduced request handlers route execution through scheduled tasks.
- Violation handling: Code submissions introducing direct synchronous computation or unmanaged thread spawning in the event loop are rejected during code review.
- Exception process: Exceptions for trivial zero-cost metadata queries require written justification and sign-off from server subsystem maintainers.
