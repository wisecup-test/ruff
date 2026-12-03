---
version: 2
name: cross-cutting-iter-iterator-pipeline-composition-itera-0b07
description: "Adoption of std::iter for Iterator Pipeline Composition: Iterator Chains Not Collect Elements Intermediate"
metadata:
  actual:
    adr_id: 0b0755cc-1fac-42e7-bd7a-5307aa2425e0
    status: accepted
    candidate_group_id: 28dabd27-b88e-479f-b2fd-a6500c6366ad
    evidence:
      source: deep
  scope:
    root: crates/ruff_linter
    paths:
      - src/rules/**
---

# Adoption of std::iter for Iterator Pipeline Composition: Iterator Chains Not Collect Elements Intermediate

Scope: applies to `crates/ruff_linter/src/rules/**`.

These rules are ALWAYS ACTIVE for:
- Sequence transformations, AST traversals, and token stream evaluations across rule validation modules.
- Categorization routines and import sorting checks processing multi-element sequence collections.

### Rules

- **R-0B0755CC-001** MUST_NOT: Iterator chains MUST_NOT collect elements into intermediate collections when downstream consumers only require sequential inspection or single-element reduction.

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
