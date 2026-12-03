---
version: 2
name: cross-cutting-io-write-streaming-sink-diagnostic-1303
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

Scope: applies to `crates/ruff_linter/src/message/**`.

These rules are ALWAYS ACTIVE for:
- Diagnostic message emitter implementations formatting diagnostics for terminal, structured, or file outputs
- Test harness utilities capturing diagnostic output in memory buffers

### Rules

- **R-13036073-001** SHOULD: Diagnostic message emitter implementations SHOULD accept the output sink as a mutable reference to support both dynamic dispatch trait objects and concrete buffer sinks.

### Verify

- Discover and run the repository test runner targeting diagnostic emitter test suites
- Discover and execute repository lint and type verification checks across emitter modules

**Accept when:**

- All diagnostic emitter tests execute and pass with zero failures
- Emitter output capture functions successfully serialize diagnostics into in-memory writer sinks without error

<enforcement>
Claude Code MUST NOT skip or defer verification.
- Verified by: Automated continuous integration test and verification pipelines
- Verified by: Peer code review verifying new emitter implementations conform to the std::io::Write sink pattern
- Violation handling: Pull requests introducing emitters that allocate monolithic strings or write directly to global process streams will be rejected during review
- Violation handling: Violations identified during automated checks must be refactored to use the streaming writer contract before merging
- Exception process: Exceptions require documented justification and sign-off from the subsystem maintainer
</enforcement>
