---
version: 2
name: cross-cutting-domain-enumerations-requiring-complete-v-6fb3
description: "Strum IntoEnumIterator Adoption for Exhaustive Domain Enum Traversal: Domain Enumerations Requiring Complete Variant Traversal"
metadata:
  actual:
    adr_id: 6fb385c5-8959-4c03-9cd9-05c4e72cfeec
    status: accepted
    candidate_group_id: 5cf72173-2ad8-4675-b7fe-2449550a2d34
    evidence:
      source: deep
  scope:
    root: crates/ruff_linter
    paths:
      - src/**
---

# Strum IntoEnumIterator Adoption for Exhaustive Domain Enum Traversal: Domain Enumerations Requiring Complete Variant Traversal

Scope: applies to `crates/ruff_linter/src/**`.

These rules are ALWAYS ACTIVE for:
- All domain enumerations requiring complete variant enumeration, set instantiation, or exhaustive validation across the codebase.
- Test suites requiring verification across all defined enumeration variants.

### Rules

- **R-6FB385C5-001** MUST: Domain enumerations requiring complete variant traversal or set instantiation MUST implement iteration through strum EnumIter and strum IntoEnumIterator rather than maintaining manual variant slices.

### Verify

- Discover the workspace build and test execution utility from the repository configuration, and run test suites covering enum iteration and rule registry integrity.
- Discover and run static analysis or compilation checks to verify all enum derivations compile without missing trait errors.

**Accept when:**

- All unit and integration tests exercising enum iteration via strum IntoEnumIterator execute with zero failures.
- Enum variant additions automatically populate iterable collections without manual array modifications.

<enforcement>
Claude Code MUST NOT skip or defer verification.
- Verified by: Automated continuous integration build checks verifying derivation compilation.
- Verified by: Exhaustive enum iteration unit tests verifying complete variant discovery.
- Verified by: Peer code review validating adherence to enum derivation standards.
- Violation handling: Pull requests introducing manual variant lists for iterable enums will be blocked during review.
- Violation handling: Static analysis or compilation warnings regarding unused or missing enum traits must be resolved prior to merge.
- Exception process: Submit an architectural review request outlining why strum IntoEnumIterator is unsuitable for the target enumeration.
- Exception process: Document approved exceptions in the enum definition alongside structural justification.
</enforcement>
