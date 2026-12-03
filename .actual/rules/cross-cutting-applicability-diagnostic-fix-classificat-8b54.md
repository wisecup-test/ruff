---
version: 2
name: cross-cutting-applicability-diagnostic-fix-classificat-8b54
description: "Adoption of ruff_diagnostics::Applicability for Diagnostic Fix Classification: Engineers Discover Project Dependency Manifest Repository"
metadata:
  actual:
    adr_id: 8b54dad9-facf-472c-a959-55048a40b8fd
    status: accepted
    candidate_group_id: 3d5dd6b3-9a9b-4414-b5e8-63eedb9d74de
    evidence:
      source: deep
  scope:
    root: crates/ruff_linter
    paths:
      - src/rules/**
---

# Adoption of ruff_diagnostics::Applicability for Diagnostic Fix Classification: Engineers Discover Project Dependency Manifest Repository

Scope: applies to `crates/ruff_linter/src/rules/**`.

These rules are ALWAYS ACTIVE for:
- All lint rule implementations that produce diagnostic fixes or code suggestions.
- Modules within rule domains implementing diagnostic transformation helpers.

### Rules

- **R-8B54DAD9-001** MUST: Engineers MUST discover the project dependency manifest and repository lock artifact to verify the exact resolved version before integrating or updating shared diagnostic interfaces.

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
