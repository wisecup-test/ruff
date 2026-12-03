---
version: 2
name: cross-cutting-ranged-universal-source-range-positionin-5714
description: "Adoption of ruff_text_size::Ranged for Universal Source Range Positioning: Diagnostic Rules Ast Analysis Handlers Not"
metadata:
  actual:
    adr_id: 5714aa99-8565-4cc3-8ffc-2583d4e58da4
    status: accepted
    candidate_group_id: ca27aae8-993c-46bd-bc3b-05a40567f369
    evidence:
      source: deep
  scope:
    root: crates/ruff_linter
    paths:
      - src/**
---

# Adoption of ruff_text_size::Ranged for Universal Source Range Positioning: Diagnostic Rules Ast Analysis Handlers Not

Scope: applies to `crates/ruff_linter/src/**`.

These rules are ALWAYS ACTIVE for:
- Rule modules and checker components performing AST inspection, token analysis, or diagnostic violation reporting.
- Syntax node representations and diagnostic emission structures requiring source coordinate tracking.

### Rules

- **R-5714AA99-001** MUST_NOT: Diagnostic rules and AST analysis handlers MUST NOT bypass ruff_text_size::Ranged by computing manual character offsets or maintaining separate position tracking fields.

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
