---
version: 2
name: cross-cutting-lint-rules-semantic-helpers-not-be04
description: "Adoption of ruff_text_size for Source Code Span Representation: Lint Rules Semantic Helpers Not Use"
metadata:
  actual:
    adr_id: be04ab8f-1337-4ba6-8b41-5e41632c9a87
    status: accepted
    candidate_group_id: 2f8622b1-d997-45cb-85b6-57c4e3b02988
    evidence:
      source: deep
  scope:
    root: crates/ruff_linter
    paths:
      - src/rules/**
---

# Adoption of ruff_text_size for Source Code Span Representation: Lint Rules Semantic Helpers Not Use

Scope: applies to `crates/ruff_linter/src/rules/**`.

These rules are ALWAYS ACTIVE for:
- Rule definitions and helper functions within lint rule modules
- Diagnostic reporting and violation construction routines
- Abstract syntax tree node and token boundary inspections

### Rules

- **R-BE04AB8F-001** MUST_NOT: Lint rules and semantic helpers MUST_NOT use raw pointer arithmetic, arbitrary offset integer pairs, or string slice indexing without wrapping source spans in TextRange.

### Verify

- find . -maxdepth 2 -type f \( -name "*manifest*" -o -name "*lock*" \) | head -n 1
- echo "Run discovered repository test runner across rule suites to verify span assertions"

**Accept when:**

- All rule implementations compile cleanly with zero coordinate conversion warnings
- Test suites pass for all lint rules validating diagnostic span ranges against source code

<enforcement>
Claude Code MUST NOT skip or defer verification.
- Verified by: Continuous integration static analysis checks and workspace test runner execution
- Verified by: Automated compiler type checking ensuring all diagnostic spans conform to TextRange
- Verified by: Peer code review for all new rule submissions
- Violation handling: Build rejection on compilation errors or test failures arising from incompatible range types
- Violation handling: Code review change requests for any changes introducing primitive integer pairs for source spans
- Exception process: Submit an architectural review request documenting why external protocol constraints necessitate non-standard span representations
</enforcement>
