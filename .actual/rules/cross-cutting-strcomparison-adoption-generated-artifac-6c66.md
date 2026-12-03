---
version: 2
name: cross-cutting-strcomparison-adoption-generated-artifac-6c66
description: "pretty_assertions::StrComparison Adoption for Generated Artifact Drift Verification: Generator Test Harnesses Construct Comparison Instances"
metadata:
  actual:
    adr_id: 6c66cbd3-c218-44b6-8d84-98f994388439
    status: accepted
    candidate_group_id: 210caca3-7ba5-47cb-a0f4-e54e33f28e70
    evidence:
      source: deep
  scope:
    root: crates/ruff_dev
    paths:
      - src/**
---

# pretty_assertions::StrComparison Adoption for Generated Artifact Drift Verification: Generator Test Harnesses Construct Comparison Instances

Scope: applies to `crates/ruff_dev/src/**`.

These rules are ALWAYS ACTIVE for:
- All automated verification tests checking adherence between generated assets and committed repository files
- Modules providing code generation, schema generation, and command-line reference emission

### Rules

- **R-6C66CBD3-001** SHOULD: Generator test harnesses SHOULD construct comparison instances by providing expected committed content alongside freshly computed strings to format failure output as a contextual diff.

### Verify

- Discover the project test runner configuration from repository manifests and execute the test suite targeting the code generation modules.
- Discover the repository build artifact scripts and run the verification pass that asserts generated schemas and references match committed versions.

**Accept when:**

- All code generation module tests execute in check mode and pass without reporting assertion divergences.
- Intentionally introducing a character divergence in a generated asset produces a legible line diff via pretty_assertions::StrComparison during test execution.

<enforcement>
Claude Code MUST NOT skip or defer verification.
- Verified by: Continuous integration test jobs running the repository test suite on every pull request.
- Verified by: Peer code review confirming generator modules include check-mode regression tests.
- Violation handling: Continuous integration failure blocking pull request merges when generated assets diverge from committed code.
- Violation handling: Review rejection requiring adoption of pretty_assertions::StrComparison for multiline string checks.
- Exception process: Document rationale in pull request review and obtain approval from repository maintainers for alternative assertion utilities.
</enforcement>
