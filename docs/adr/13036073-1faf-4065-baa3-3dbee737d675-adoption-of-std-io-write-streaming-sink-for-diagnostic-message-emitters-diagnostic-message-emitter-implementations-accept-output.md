---
version: 2
name: 13036073-1faf-4065-baa3-3dbee737d675-adoption-of-std-io-write-streaming-sink-for-diagnostic-message-emitters-diagnostic-message-emitter-implementations-accept-output
description: "Adoption of std::io::Write Streaming Sink for Diagnostic Message Emitters: Diagnostic Message Emitter Implementations Accept Output"
metadata:
  actual:
    adr_id: 13036073-1faf-4065-baa3-3dbee737d675
    status: accepted
    candidate_group_id: 840aa410-4362-4382-ab81-07c66bfc0685
    evidence:
      source: deep
  scope:
    root: crates/ruff_linter
    paths:
      - src/message/**
---

# Adoption of std::io::Write Streaming Sink for Diagnostic Message Emitters: Diagnostic Message Emitter Implementations Accept Output

Date: 2025-05-18
Deciders: Detection Pipeline (automated)

## Scope Paths

Root: `crates/ruff_linter`

Applies to:
- `src/message/**`

## Context

- Diagnostic emission requires rendering diagnostic records into diverse destination targets including terminal displays, structured machine-readable formats, and in-memory test buffers.
- Directly writing to standard output or instantiating intermediate monolithic strings introduces destination coupling and induces unnecessary heap allocation overhead.
- Adopting the standard std::io::Write trait establishes a unified interface contract across diagnostic message emitters.

## Problem Statement

Diagnostic formatting implementations must support disparate serialization sinks without binding to concrete destination devices or imposing excessive intermediate memory buffering. Without a standardized streaming output contract, formatters diverge in their output conventions, impeding reusability across CLI streams, structured reporting formats, and test harnesses.

## Decision

- **R-13036073-001** SHOULD: Diagnostic message emitter implementations SHOULD accept the output sink as a mutable reference to support both dynamic dispatch trait objects and concrete buffer sinks.

## Policy Block

In scope:

- Diagnostic message emitter implementations formatting diagnostics for terminal, structured, or file outputs
- Test harness utilities capturing diagnostic output in memory buffers

Out of scope:

- Internal diagnostic parsing routines that do not format or emit messages
- In-memory AST transformation and rule evaluation passes that operate prior to message serialization

Exceptions:

- **EXC-20-001** A specialized diagnostics consumer requires an in-memory structured object model rather than a serialized byte stream
  Approval: Subsystem maintainer approval
  Documentation: Document architectural justification in the consumer module header

## Rationale

- Standardizing on std::io::Write enables identical formatting logic to stream to standard output, standard error, filesystem files, or in-memory byte vectors.
- Streaming serialization directly into a writer sink avoids intermediate allocations of large output strings, optimizing throughput and memory usage during bulk linting runs.
- Reusing standard library I/O primitives avoids introducing superfluous third-party abstraction layers for stream writing.

## Consequences

Positive:

- Diagnostic emitters operate interchangeably across physical terminal streams, structured files, and in-memory test buffers
- Eliminates large intermediate string allocations during diagnostic emission, lowering memory footprint
- Simplifies regression and snapshot testing by allowing test suites to capture output directly into vector sinks

Negative:

- Callers must manage write errors and stream flushes through standard I/O error semantics
- Requires writer abstraction or dynamic trait object passing across the emission boundary

## Alternatives

- Materializing diagnostic formatting into allocated String return values (rejected)
  Rejected because: Incurs significant heap allocation overhead on every diagnostic emission and fails to stream large reports efficiently
  When valid: Only acceptable for small one-off diagnostics where streaming infrastructure is unnecessary
- Directly writing diagnostic output to process standard output and standard error handles (rejected)
  Rejected because: Couples formatting logic to global process handles, making automated snapshot testing and file redirection difficult and fragile
  When valid: Acceptable only in standalone CLI entry points that do not require reusable formatting logic

## Risks

- Incomplete writes or silent buffer truncation if downstream write sinks fail without error propagation
  Mitigation: Ensure emitters propagate write results through standard error handling mechanisms
  Owner: Engineering team
- Performance degradation if unbuffered write sinks are invoked with frequent tiny write calls
  Mitigation: Encourage buffered writer wrappers at the call site when writing to external I/O targets
  Owner: Engineering team

## Implementation Notes

- DISCOVERY POLICY (MANDATORY): This ADR omits all tool names, file names, commands, package managers, and version numbers. The consumer MUST derive them from the project repository.

LOCK-VERSION GROUNDING (MANDATORY) — before writing code that uses a versioned library, execute in order:
1. Find the dependency manifest in the repo. It declares ranges, not installed versions.
2. Identify the build tool from the manifest.
3. Inspect the repository lock or resolution artifact to determine the exact resolved version. This artifact is authoritative; build-tool output only verifies the active environment matches it.
4. Look up the official documentation, changelog, or public API reference for that exact version. Do not use training-data recall — fetch or search the public internet for version-specific docs.
5. Confirm every API, class, or function you will call exists in that exact version's documentation before using it.
6. For version-sensitive behavior, re-run steps 3-5 per dependency at point of use.
- When constructing new emitter implementations, define emission methods that accept a mutable reference to an output sink conforming to std::io::Write.
- For unit and snapshot testing of emitter behavior, capture output using an in-memory byte buffer that implements std::io::Write and convert to UTF-8 text upon completion.

## Continuation Context

Verify commands:

- Discover and run the repository test runner targeting diagnostic emitter test suites
- Discover and execute repository lint and type verification checks across emitter modules

Accept when:

- All diagnostic emitter tests execute and pass with zero failures
- Emitter output capture functions successfully serialize diagnostics into in-memory writer sinks without error

## Enforcement

- Verified by: Automated continuous integration test and verification pipelines
- Verified by: Peer code review verifying new emitter implementations conform to the std::io::Write sink pattern
- Violation handling: Pull requests introducing emitters that allocate monolithic strings or write directly to global process streams will be rejected during review
- Violation handling: Violations identified during automated checks must be refactored to use the streaming writer contract before merging
- Exception process: Exceptions require documented justification and sign-off from the subsystem maintainer
