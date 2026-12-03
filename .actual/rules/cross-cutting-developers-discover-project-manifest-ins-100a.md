---
version: 2
name: cross-cutting-developers-discover-project-manifest-ins-100a
description: "ruff_python_trivia Library Adoption for Python Whitespace Classification: Developers Discover Project Manifest Inspect Authoritative"
metadata:
  actual:
    adr_id: 100a20f6-d188-4820-b9aa-d5a3de5ccbd2
    status: accepted
    candidate_group_id: 4592f3da-caa1-49d4-ad1d-ac640ac2cc18
    evidence:
      source: deep
  scope:
    root: crates/ruff_linter
    paths:
      - src/rules/**
---

# ruff_python_trivia Library Adoption for Python Whitespace Classification: Developers Discover Project Manifest Inspect Authoritative

Scope: applies to `crates/ruff_linter/src/rules/**`.

These rules are ALWAYS ACTIVE for:
- All lint rules, diagnostic checkers, and AST visitor routines that inspect or validate whitespace, trivia, comments, or token spacing.
- Workspace modules performing source text tokenization, logical line generation, or source range locator operations.

### Rules

- **R-100A20F6-001** MUST: Developers MUST discover the project manifest and inspect the authoritative lock artifact to verify the exact resolved version and workspace linkage of ruff_python_trivia before introducing new calls.

### Verify

- Discover and run the project test suite covering lint rules and logical line parsing to verify trivia classification behavior.
- Discover and execute the project compilation and linting verification scripts to ensure uniform dependency usage and rule compliance.

**Accept when:**

- All rule unit tests and integration tests pass without lexical trivia detection regressions.
- No ad-hoc whitespace evaluation logic is implemented within rule modules.

<enforcement>
Claude Code MUST NOT skip or defer verification.
- Verified by: Automated continuous integration test execution across the workspace.
- Verified by: Peer code review during rule contribution and modification.
- Violation handling: Pull requests introducing ad-hoc whitespace detection or bypassing ruff_python_trivia will be blocked until refactored.
- Exception process: Architectural exceptions require approval from core maintainers documented in a dedicated issue outlining why Python lexical trivia standards do not apply.
</enforcement>
