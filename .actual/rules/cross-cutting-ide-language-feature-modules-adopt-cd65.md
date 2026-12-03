---
version: 2
name: cross-cutting-ide-language-feature-modules-adopt-cd65
description: "Adoption of ruff_text_size for Source Range Representation in IDE Services: Ide Language Feature Modules Adopt Textrange"
metadata:
  actual:
    adr_id: cd6567ef-6f81-4d1d-8012-60e093571258
    status: accepted
    candidate_group_id: 0937ac36-f359-4df9-82ea-2562a9300905
    evidence:
      source: deep
  scope:
    root: crates/ty_ide
    paths:
      - src/**
---

# Adoption of ruff_text_size for Source Range Representation in IDE Services: Ide Language Feature Modules Adopt Textrange

Scope: applies to `crates/ty_ide/src/**`.

These rules are ALWAYS ACTIVE for:
- Implementation of IDE language intelligence features including code actions, inlay hints, and diagnostic markers
- Modules responsible for AST node range resolution and source text coordinate transformation

### Rules

- **R-CD6567EF-001** MUST: IDE language feature modules MUST adopt TextRange from the ruff_text_size library as the canonical type for defining source code coordinates, selection spans, and diagnostic target ranges.

### Verify

- # Discover the project build system and execute the primary test suite for IDE modules
- # Discover and run static analysis checks validating range type usage across language feature crates

**Accept when:**

- All IDE language service test suites pass including snapshot assertions
- Code actions and hint generators exclusively use TextRange and TextSize for source span representations without raw offset leaks

<enforcement>
Claude Code MUST NOT skip or defer verification.
- Verified by: Automated continuous integration build checks verifying strict type conformance across language feature crates
- Verified by: Code review gating public API contracts in IDE service modules against raw integer offset exposures
- Violation handling: Build failures caused by compiler type mismatches when passing raw integers instead of coordinate primitives
- Violation handling: Rejection of pull requests introducing unvalidated index arithmetic or bypassing range types in public interfaces
- Exception process: Submit an architecture exception request detailing why protocol boundaries cannot use native TextRange adapters
- Exception process: Require review and written sign-off from the tooling architecture team before merging custom range abstractions
</enforcement>
