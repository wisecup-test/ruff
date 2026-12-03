---
version: 2
name: cross-cutting-ranged-universal-source-range-positionin-e7e5
description: "Adoption of ruff_text_size::Ranged for Universal Source Range Positioning: Developers Discover Project Dependency Manifest Inspect"
metadata:
  actual:
    adr_id: e7e56b82-492a-4f79-a64c-f1fb27aab7ba
    status: accepted
    candidate_group_id: ca27aae8-993c-46bd-bc3b-05a40567f369
    evidence:
      source: deep
  scope:
    root: crates/ruff_linter
    paths:
      - src/**
---

# Adoption of ruff_text_size::Ranged for Universal Source Range Positioning: Developers Discover Project Dependency Manifest Inspect

Scope: applies to `crates/ruff_linter/src/**`.

These rules are ALWAYS ACTIVE for:
- Rule modules and checker components performing AST inspection, token analysis, or diagnostic violation reporting.
- Syntax node representations and diagnostic emission structures requiring source coordinate tracking.

### Rules

- **R-E7E56B82-001** MUST: Developers MUST discover the project dependency manifest and inspect the repository lock artifact to verify the exact resolved version of ruff_text_size before calling its public interfaces.

### Verify

- Discover the workspace build and test execution script from repository manifests and run the test suite for all lint rule crates.
- Discover the static analysis validation task from repository configuration files to verify that all syntax tree node implementations satisfy range trait constraints.

**Accept when:**

- All diagnostic rules and checker modules compile without errors against ruff_text_size::Ranged.
- Workspace test suites for lint rules and diagnostic span reporters pass completely.

<enforcement>
Claude Code MUST NOT skip or defer verification.
- Verified by: Automated compilation and type-checking in continuous integration pipelines.
- Verified by: Code review checks verifying that rules utilize the standardized range trait rather than raw index arithmetic.
- Violation handling: Compile-time rejection when syntax elements do not satisfy trait bounds.
- Violation handling: Code review blockage requiring refactoring of manual offset calculations into standard range calls.
- Exception process: Formal review by the core framework maintainers for specialized modules requiring alternate coordinate systems.
</enforcement>
