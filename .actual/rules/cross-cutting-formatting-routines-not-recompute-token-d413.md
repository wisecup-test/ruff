---
version: 2
name: cross-cutting-formatting-routines-not-recompute-token-d413
description: "Adoption of ruff_python_trivia for AST Trivia and Range Analysis: Formatting Routines Not Recompute Token Trivia"
metadata:
  actual:
    adr_id: d413db11-4549-45ff-9097-5088f8151f03
    status: accepted
    candidate_group_id: a5facd11-d03d-4630-99b0-ceac74b32709
    evidence:
      source: deep
  scope:
    root: crates/ruff_python_formatter
    paths:
      - src/**
---

# Adoption of ruff_python_trivia for AST Trivia and Range Analysis: Formatting Routines Not Recompute Token Trivia

Scope: applies to `crates/ruff_python_formatter/src/**`.

These rules are ALWAYS ACTIVE for:
- Syntax formatting passes and expression layout logic requiring trivia or parenthesization inspection.
- Range querying workflows that correlate AST node boundaries with surrounding source trivia.

### Rules

- **R-D413DB11-001** MUST_NOT: Formatting routines MUST_NOT recompute token trivia or re-parse parenthesized expressions when precomputed TriviaRanges are accessible within the formatting context.

### Verify

- Discover the repository build tool from the project manifest and run all unit test suites targeting trivia range extraction.
- Discover and execute the project test runner to validate parenthesized expression handling across formatting test fixtures.

**Accept when:**

- All automated tests verifying trivia range detection and parenthesized expression boundaries pass successfully.
- Syntax formatting pipelines accurately resolve trivia ranges across all test suites without re-scanning raw source text.

<enforcement>
Claude Code MUST NOT skip or defer verification.
- Verified by: Continuous integration test suites executed against proposed changes.
- Verified by: Peer code review validating that layout decisions consume trivia queries via shared context structures.
- Violation handling: Pull requests introducing ad hoc trivia tokenization or raw source slicing in formatting logic will be rejected pending refactoring.
- Exception process: Exceptions require approval from architectural maintainers following documented technical justification detailing why standard trivia range collections are insufficient.
</enforcement>
