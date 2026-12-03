---
version: 2
name: cross-cutting-token-tokens-lexical-syntax-inspection-42ee
description: "Adoption of ruff_python_ast::token::Tokens for Lexical Syntax Inspection: Rule Implementations Not Implement Custom Tokenization"
metadata:
  actual:
    adr_id: 42eef9fc-968f-42ed-bec9-04cf7361fe5c
    status: accepted
    candidate_group_id: 7bfecd25-48ed-444c-8396-81570ba69767
    evidence:
      source: deep
  scope:
    root: crates/ruff_linter
    paths:
      - src/importer/**
      - src/rules/**
---

# Adoption of ruff_python_ast::token::Tokens for Lexical Syntax Inspection: Rule Implementations Not Implement Custom Tokenization

Scope: applies to `crates/ruff_linter/src/importer/**`, `crates/ruff_linter/src/rules/**`.

These rules are ALWAYS ACTIVE for:
- Linter rules and import-management modules performing source-level token inspection and code rewriting.
- AST analysis components requiring alignment between abstract syntax nodes and lexical trivia.

### Rules

- **R-42EEF9FC-001** MUST_NOT: Rule implementations MUST NOT implement custom tokenization mechanisms or bypass the standardized token container when accessing lexical tokens.

### Verify

- Discover and run the project verification suite to validate that rule modules compile and pass syntax tree assertions.
- Execute repository lint and formatting test fixtures to ensure token-aware source rewriting preserves code formatting and comments.

**Accept when:**

- All rule implementations requiring token stream analysis pass automated syntax tree and rule test suites.
- Automated source code rewrites and import reorganization routines preserve adjacent trivia, comments, and formatting without token displacement.

<enforcement>
Claude Code MUST NOT skip or defer verification.
- Verified by: Continuous integration test suites and automated rule regression checks.
- Verified by: Architectural review and peer code review for new rule additions and source transformation logic.
- Violation handling: Pull requests introducing independent tokenizers or bypassing the standardized token container will be blocked at review.
- Exception process: Exceptions must be submitted to the compiler architecture team with empirical benchmarks demonstrating that token access is unnecessary for the diagnostic.
</enforcement>
