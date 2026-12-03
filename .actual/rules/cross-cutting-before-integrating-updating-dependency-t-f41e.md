---
version: 2
name: cross-cutting-before-integrating-updating-dependency-t-f41e
description: "Adoption of ruff_python_trivia for AST Trivia and Range Analysis: Before Integrating Updating Dependency Types Workspace"
metadata:
  actual:
    adr_id: f41e3f51-5f90-4224-a65a-1c1466b72197
    status: accepted
    candidate_group_id: a5facd11-d03d-4630-99b0-ceac74b32709
    evidence:
      source: deep
  scope:
    root: crates/ruff_python_formatter
    paths:
      - src/**
---

# Adoption of ruff_python_trivia for AST Trivia and Range Analysis: Before Integrating Updating Dependency Types Workspace

Scope: applies to `crates/ruff_python_formatter/src/**`.

These rules are ALWAYS ACTIVE for:
- Syntax formatting passes and expression layout logic requiring trivia or parenthesization inspection.
- Range querying workflows that correlate AST node boundaries with surrounding source trivia.

### Rules

- **R-F41E3F51-001** MUST: Before integrating or updating dependency types from the workspace or external sources, the consumer MUST inspect the repository lock artifact and verify the exact resolved version.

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
