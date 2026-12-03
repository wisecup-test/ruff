---
version: 2
name: cross-cutting-semanticmodel-semantic-analysis-symbol-r-df82
description: "Adoption of ruff_python_semantic::SemanticModel for Semantic Analysis and Symbol Resolution: Rules Leverage Scope Metadata Such Kind"
metadata:
  actual:
    adr_id: df82ae90-efee-478b-a583-3e58f1accad8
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

# Adoption of ruff_python_semantic::SemanticModel for Semantic Analysis and Symbol Resolution: Rules Leverage Scope Metadata Such Kind

Scope: applies to `crates/ruff_linter/src/fix/**`, `crates/ruff_linter/src/rules/**`.

These rules are ALWAYS ACTIVE for:
- Rule implementations and diagnostic helpers within the linter engine requiring contextual, semantic, or binding information.
- Transformations and automated fixes that depend on resolved symbol names and import definitions.

### Rules

- **R-DF82AE90-001** MAY: Rules MAY leverage scope metadata such as scope kind and active module identifiers exposed through ruff_python_semantic::SemanticModel to restrict rule evaluation context.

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
