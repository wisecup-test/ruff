---
version: 2
name: cross-cutting-iter-iterator-pipeline-composition-synta-62c5
description: "Adoption of std::iter for Iterator Pipeline Composition: Syntax Analysis Routines Rule Inspection Logic"
metadata:
  actual:
    adr_id: 62c528f5-6354-4712-92fe-9c9b6b1f4685
    status: accepted
    candidate_group_id: 28dabd27-b88e-479f-b2fd-a6500c6366ad
    evidence:
      source: deep
  scope:
    root: crates/ruff_linter
    paths:
      - src/rules/**
---

# Adoption of std::iter for Iterator Pipeline Composition: Syntax Analysis Routines Rule Inspection Logic

Scope: applies to `crates/ruff_linter/src/rules/**`.

These rules are ALWAYS ACTIVE for:
- Sequence transformations, AST traversals, and token stream evaluations across rule validation modules.
- Categorization routines and import sorting checks processing multi-element sequence collections.

### Rules

- **R-62C528F5-001** MUST: Syntax analysis routines and rule inspection logic MUST utilize the std::iter module abstractions to perform sequence transformations rather than instantiating temporary heap-allocated intermediate buffers.

### Verify

- Discover and execute the repository test suite to verify that rule logic using iterator pipelines maintains behavioral parity.
- Run the project linting and static verification checks to confirm compliance with iterator composition constraints.
- Execute project benchmark suites to ensure sequence processing maintains expected memory allocation and execution latency thresholds.

**Accept when:**

- All unit and integration tests across rule modules pass without regressions.
- Static analysis checks confirm sequence transformations adhere to pipeline rules without redundant intermediate allocations.
- Benchmark evaluations demonstrate zero regression in execution throughput and memory consumption across rule evaluation passes.

<enforcement>
Claude Code MUST NOT skip or defer verification.
- Verified by: Automated continuous integration test and lint validation workflows.
- Verified by: Peer code review focusing on syntax tree traversal constructs and collection allocations.
- Violation handling: Automated continuous integration pipeline failure upon detecting unapproved intermediate collection instantiations in rule evaluation paths.
- Violation handling: Code review rejection for pull requests introducing non-compliant mutable traversal loops.
- Exception process: Submit an architectural exception request accompanied by performance profiling data demonstrating the necessity of imperative or alternative collection structures.
- Exception process: Obtain formal approval from module maintainers before merging code that diverges from iterator pipeline patterns.
</enforcement>
