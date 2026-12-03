---
version: 2
name: cross-cutting-test-cases-render-semantic-results-9e2a
description: "insta Inline Snapshot Testing for IDE Semantic Analysis and Diagnostic Verification: Test Cases Render Semantic Results Structured"
metadata:
  actual:
    adr_id: 9e2a9bc8-ac41-4f55-9709-906a3da4ccbd
    status: accepted
    candidate_group_id: c75897d0-8264-48ae-ab56-a58fe38a67fd
    evidence:
      source: deep
  scope:
    root: crates/ty_ide
    paths:
      - src/**
---

# insta Inline Snapshot Testing for IDE Semantic Analysis and Diagnostic Verification: Test Cases Render Semantic Results Structured

Scope: applies to `crates/ty_ide/src/**`.

These rules are ALWAYS ACTIVE for:
- Unit and integration tests covering language server features, compiler diagnostics, and code actions.
- Tests validating multi-line formatted text outputs, span decorations, and code transformations.

### Rules

- **R-9E2A9BC8-001** SHOULD: Test cases SHOULD render semantic results into structured, human-readable diagnostic formats including file paths, line-column numbers, and visual range markers prior to snapshot comparison.

### Verify

- Discover the workspace test runner from the repository configuration and execute the unit test suites covering language service features.
- Execute the project snapshot review command in verification mode to detect unresolved or mismatched snapshots across the workspace.

**Accept when:**

- All snapshot assertions match rendered diagnostic and semantic output without pending review discrepancies.
- Visual span annotations and diagnostic outputs in inline snapshots accurately reflect expected semantic analysis results.

<enforcement>
Claude Code MUST NOT skip or defer verification.
- Verified by: Automated integration test suites enforcing snapshot fidelity during continuous integration checks.
- Verified by: Peer code reviews verifying that snapshot diffs correspond directly to intentional semantic changes.
- Violation handling: Continuous integration builds fail when snapshot mismatches or unstaged snapshot modifications are detected.
- Violation handling: Pull requests introducing unreviewed snapshot churn or bypassing snapshot harnesses are rejected.
- Exception process: Exceptions permitting non-snapshot verification must be documented in test module headers and approved by testing leads during architectural review.
</enforcement>
