---
version: 2
name: cross-cutting-printer-scheduling-manage-element-emissi-81d3
description: "ruff_formatter FormatElement IR and PrintQueue Architecture: Printer Scheduling Manage Element Emission Through"
metadata:
  actual:
    adr_id: 81d3d626-5343-4574-99a1-6ec176b406bc
    status: accepted
    candidate_group_id: 99c5aad0-2d83-42ed-a1f3-530e11b7736c
    evidence:
      source: deep
  scope:
    root: crates/ruff_formatter
    paths:
      - src/**
---

# ruff_formatter FormatElement IR and PrintQueue Architecture: Printer Scheduling Manage Element Emission Through

Scope: applies to `crates/ruff_formatter/src/**`.

These rules are ALWAYS ACTIVE for:
- Code formatting pipeline modules responsible for converting syntax trees into formatted text
- Printer queue and element layout evaluation components

### Rules

- **R-81D3D626-001** MUST: Printer scheduling MUST manage element emission through `PrintQueue` using pop and extend-back operations to evaluate deferred formatting contexts.

### Verify

- Discover the workspace test execution configuration and run test suites targeted at formatting element and printer queue components.
- Execute the repository linter and contract verification task to confirm public API contracts and visibility restrictions remain satisfied.

**Accept when:**

- All unit tests covering queue operations, text width computations, and newline normalizations pass without regression.
- Intermediate representation contracts remain confined to designated formatting pipeline boundaries without leaking internal queue types.

<enforcement>
Claude Code MUST NOT skip or defer verification.
- Verified by: Continuous integration automated test suite execution
- Verified by: Peer code review verification of formatting element lowering contracts
- Violation handling: Pull requests bypassing the intermediate representation queue or performing direct string rendering are blocked by continuous integration checks.
- Violation handling: Architectural violations must be refactored to use standard formatting element constructs before merge approval.
- Exception process: Exceptions require documented justification demonstrating measurable performance or semantic limitations of the queue intermediate representation, subject to lead maintainer review.
</enforcement>
