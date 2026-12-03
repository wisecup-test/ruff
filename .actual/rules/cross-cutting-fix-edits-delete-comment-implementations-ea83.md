---
version: 2
name: cross-cutting-fix-edits-delete-comment-implementations-ea83
description: "Standardized Comment Removal via crate::fix::edits::delete_comment: Implementations Utilizing Crate Fix Edits Delete"
metadata:
  actual:
    adr_id: ea832511-b27a-4b1d-ad7c-e7f5f24edab4
    status: accepted
    candidate_group_id: 28a5dd6e-28fb-4b74-973d-031d1fe99bcb
    evidence:
      source: deep
  scope:
    root: crates/ruff_linter
    paths:
      - src/checkers/**
      - src/rules/ruff/rules/**
---

# Standardized Comment Removal via crate::fix::edits::delete_comment: Implementations Utilizing Crate Fix Edits Delete

Scope: applies to `crates/ruff_linter/src/checkers/**`, `crates/ruff_linter/src/rules/ruff/rules/**`.

These rules are ALWAYS ACTIVE for:
- Automated diagnostic fix implementations that delete suppression comments
- Automated diagnostic fix implementations that delete invalid or obsolete directive comments
- Checker routines managing inline suppression comment lifecycles

### Rules

- **R-EA832511-001** MUST: Implementations utilizing crate::fix::edits::delete_comment MUST supply the active source locator and comment trivia ranges to ensure whitespace and newline boundaries are accurately resolved.

### Verify

- Discover and run the project test suite covering linter rule fix generation to verify comment removal behavior.
- Discover and run the repository linter and static verification checks to confirm compliance with fix edit conventions.

**Accept when:**

- All automated fixes deleting suppression or invalid directive comments generate edits through crate::fix::edits::delete_comment.
- Project test suites verify that comment deletion preserves surrounding whitespace and line break invariants without syntactic regressions.

<enforcement>
Claude Code MUST NOT skip or defer verification.
- Verified by: Automated continuous integration test suites asserting fix generation and trivia retention.
- Verified by: Static verification checks enforcing internal module usage conventions.
- Verified by: Peer review during pull requests affecting diagnostic fixes.
- Violation handling: Pull requests introducing manual comment range slicing will be blocked during automated review.
- Violation handling: Contributors will be directed to refactor the fix generation to utilize crate::fix::edits::delete_comment.
- Exception process: Submit an architectural exception request detailing why the centralized comment deletion utility cannot satisfy the rule requirements.
- Exception process: Obtain review and approval from core module maintainers prior to merging custom edit implementations.
</enforcement>
