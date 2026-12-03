---
version: 2
name: cross-cutting-lint-rule-implementations-syntax-inspect-6dd7
description: "Adoption of ruff_text_size for Source Code Span Representation: Lint Rule Implementations Syntax Inspection Modules"
metadata:
  actual:
    adr_id: 6dd7f563-eb92-4bef-9844-b29479a76761
    status: accepted
    candidate_group_id: 2f8622b1-d997-45cb-85b6-57c4e3b02988
    evidence:
      source: deep
  scope:
    root: crates/ruff_linter
    paths:
      - src/rules/**
---

# Adoption of ruff_text_size for Source Code Span Representation: Lint Rule Implementations Syntax Inspection Modules

Scope: applies to `crates/ruff_linter/src/rules/**`.

These rules are ALWAYS ACTIVE for:
- Rule definitions and helper functions within lint rule modules
- Diagnostic reporting and violation construction routines
- Abstract syntax tree node and token boundary inspections

### Rules

- **R-6DD7F563-001** MUST: All lint rule implementations and syntax inspection modules MUST represent source text byte spans using ruff_text_size::TextRange rather than primitive integer tuples or custom range types.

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
