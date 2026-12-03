---
version: 2
name: cross-cutting-strcomparison-adoption-generated-artifac-b95c
description: "pretty_assertions::StrComparison Adoption for Generated Artifact Drift Verification: Generated Artifact Drift Verification Tests Use"
metadata:
  actual:
    adr_id: b95c5156-286d-4b31-bb41-ebc033bf5543
    status: accepted
    candidate_group_id: 210caca3-7ba5-47cb-a0f4-e54e33f28e70
    evidence:
      source: deep
  scope:
    root: crates/ruff_dev
    paths:
      - src/**
---

# pretty_assertions::StrComparison Adoption for Generated Artifact Drift Verification: Generated Artifact Drift Verification Tests Use

Scope: applies to `crates/ruff_dev/src/**`.

These rules are ALWAYS ACTIVE for:
- All automated verification tests checking adherence between generated assets and committed repository files
- Modules providing code generation, schema generation, and command-line reference emission

### Rules

- **R-B95C5156-001** MUST: Generated artifact drift verification tests MUST use pretty_assertions::StrComparison to evaluate divergences between in-memory generated outputs and checked-in repository files.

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
