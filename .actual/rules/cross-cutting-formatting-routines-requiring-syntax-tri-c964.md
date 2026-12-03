---
version: 2
name: cross-cutting-formatting-routines-requiring-syntax-tri-c964
description: "Adoption of ruff_python_trivia for AST Trivia and Range Analysis: Formatting Routines Requiring Syntax Trivia Parenthesization"
metadata:
  actual:
    adr_id: c964352b-6751-4d02-afe5-a8e783479478
    status: accepted
    candidate_group_id: a5facd11-d03d-4630-99b0-ceac74b32709
    evidence:
      source: deep
  scope:
    root: crates/ruff_python_formatter
    paths:
      - src/**
---

# Adoption of ruff_python_trivia for AST Trivia and Range Analysis: Formatting Routines Requiring Syntax Trivia Parenthesization

Scope: applies to `crates/ruff_python_formatter/src/**`.

These rules are ALWAYS ACTIVE for:
- Syntax formatting passes and expression layout logic requiring trivia or parenthesization inspection.
- Range querying workflows that correlate AST node boundaries with surrounding source trivia.

### Rules

- **R-C964352B-001** MUST: Formatting routines requiring syntax trivia or parenthesization analysis MUST use ruff_python_trivia::TriviaRanges to extract and inspect trivia ranges from parsed tokens rather than manually scanning raw source slices.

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
