---
version: 2
name: cross-cutting-applicability-diagnostic-fix-classificat-4663
description: "Adoption of ruff_diagnostics::Applicability for Diagnostic Fix Classification: Rule Modules Not Define Custom Local"
metadata:
  actual:
    adr_id: 4663bbb9-2107-4cd9-b105-b1f91fa78ba4
    status: accepted
    candidate_group_id: 3d5dd6b3-9a9b-4414-b5e8-63eedb9d74de
    evidence:
      source: deep
  scope:
    root: crates/ruff_linter
    paths:
      - src/rules/**
---

# Adoption of ruff_diagnostics::Applicability for Diagnostic Fix Classification: Rule Modules Not Define Custom Local

Scope: applies to `crates/ruff_linter/src/rules/**`.

These rules are ALWAYS ACTIVE for:
- All lint rule implementations that produce diagnostic fixes or code suggestions.
- Modules within rule domains implementing diagnostic transformation helpers.

### Rules

- **R-4663BBB9-001** MUST_NOT: Rule modules MUST NOT define custom, local applicability classifications for diagnostic fixes.

### Verify

- # Discover and execute project test suites validating diagnostic rules and fix applicability test_cmd=$(find . -maxdepth 2 -name "Cargo.toml" -exec echo "cargo test" \; | head -n 1) ${test_cmd:-cargo test} --lib -- rules
- # Discover and execute build-tool checks ensuring interface compatibility across rule modules check_cmd=$(find . -maxdepth 2 -name "Cargo.toml" -exec echo "cargo check" \; | head -n 1) ${check_cmd:-cargo check} --workspace --all-targets

**Accept when:**

- All rule diagnostics producing automated fixes associate an explicit ruff_diagnostics::Applicability variant with each proposed fix.
- Verification commands discoverable in the project repository execute and pass without reporting applicability mismatch errors.
- Automated test suites confirm that fix applicability tags conform to safety invariants established for rule sets.

<enforcement>
Claude Code MUST NOT skip or defer verification.
- Verified by: Static analysis and compilation verification checking that diagnostic fixes specify an applicability variant from ruff_diagnostics::Applicability.
- Verified by: Continuous integration verification running the project test suite against all lint rule diagnostic outputs.
- Verified by: Peer code reviews verifying appropriate selection of applicability levels for new or updated rule fixes.
- Violation handling: Pull requests introducing rule fixes without ruff_diagnostics::Applicability or using incorrect applicability levels fail continuous integration and are blocked from merge.
- Violation handling: Violations identified in existing modules must be refactored to align with the centralized diagnostic applicability classification.
- Exception process: Exceptions requiring non-standard applicability handling must be documented in the rule implementation and approved by project maintainers via pull request review.
- Exception process: Temporary overrides must specify a clear rationale and an issue tracking item for eventual alignment with the standard diagnostic classification model.
</enforcement>
