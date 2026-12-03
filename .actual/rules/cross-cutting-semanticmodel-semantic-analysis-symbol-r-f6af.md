---
version: 2
name: cross-cutting-semanticmodel-semantic-analysis-symbol-r-f6af
description: "Adoption of ruff_python_semantic::SemanticModel for Semantic Analysis and Symbol Resolution: Consumers Inspect Workspace Dependency Manifest Authoritative"
metadata:
  actual:
    adr_id: f6afb17b-312e-41e5-89ec-dbbbc873736f
    status: accepted
    candidate_group_id: 2c7c9060-14a1-425f-8565-82325ac1474a
    evidence:
      source: deep
  scope:
    root: crates/ruff_linter
    paths:
      - src/fix/**
      - src/rules/**
---

# Adoption of ruff_python_semantic::SemanticModel for Semantic Analysis and Symbol Resolution: Consumers Inspect Workspace Dependency Manifest Authoritative

Scope: applies to `crates/ruff_linter/src/fix/**`, `crates/ruff_linter/src/rules/**`.

These rules are ALWAYS ACTIVE for:
- Rule implementations and diagnostic helpers within the linter engine requiring contextual, semantic, or binding information.
- Transformations and automated fixes that depend on resolved symbol names and import definitions.

### Rules

- **R-F6AFB17B-001** MUST: Consumers MUST inspect the workspace dependency manifest and authoritative resolution lock artifact to verify dependency declarations and ensure exact version alignment before consuming or modifying module APIs.

### Verify

- Discover the primary build and test automation commands from repository configuration and execute the linter test suite.
- Execute repository static analysis and module boundary checks to confirm that rule files access semantic data solely via the designated semantic model interface.

**Accept when:**

- All unit and integration tests across rule implementations pass without regressions.
- Rule implementations access symbol resolution and scope inspection exclusively through the semantic model interface.
- Automated dependency and lint checks pass with no structural boundary violations.

<enforcement>
Claude Code MUST NOT skip or defer verification.
- Verified by: Automated continuous integration test suites and static analysis passes.
- Verified by: Architecture and code reviews for all rule additions or modifications.
- Violation handling: Pull requests containing localized symbol tracking or ad-hoc scope traversals will be rejected during automated checks and code review.
- Violation handling: Violations must be refactored to utilize the centralized semantic model APIs before merge.
- Exception process: Exceptions require documented justification demonstrating why the centralized semantic model cannot support the required analysis.
- Exception process: Formal approval must be granted by the core architecture maintainers with an accompanying tracking issue to enhance the semantic model.
</enforcement>
