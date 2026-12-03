---
version: 2
name: cross-cutting-before-implementing-changes-involving-ve-2f1d
description: "ruff_text_size Adoption for Source Text Range Representation: Before Implementing Changes Involving Versioned Library"
metadata:
  actual:
    adr_id: 2f1df76b-12f8-4c03-bcf8-c4cc5056755a
    status: accepted
    candidate_group_id: 701daf05-e96c-44bb-b874-0f609619ccd1
    evidence:
      source: deep
  scope:
    root: crates/ruff_formatter
    paths:
      - src/**
---

# ruff_text_size Adoption for Source Text Range Representation: Before Implementing Changes Involving Versioned Library

Scope: applies to `crates/ruff_formatter/src/**`.

These rules are ALWAYS ACTIVE for:
- Formatting pipeline modules handling source code ranges or text slicing.
- Diagnostic error structures that communicate source positions and syntax failures.

### Rules

- **R-2F1DF76B-001** MUST: Before implementing changes involving versioned library dependencies, the consumer MUST inspect the repository dependency manifest and resolve the exact locked version from the lock artifact.

### Verify

- Discover the workspace dependency manifest and execute compilation checks through the project build tool.
- Run the project test suite using the project build system to verify diagnostic formatting and range calculations.
- Execute workspace lint and static analysis commands to ensure no raw index arithmetic is introduced.

**Accept when:**

- All formatting and diagnostic modules compile cleanly using the standardized TextRange abstraction.
- Automated tests for diagnostic error generation and range slicing pass successfully across all test suites.
- Static analysis confirms that text range operations utilize library accessors rather than unvalidated raw index manipulation.

<enforcement>
Claude Code MUST NOT skip or defer verification.
- Verified by: Continuous integration builds validating type consistency and dependency resolution.
- Verified by: Automated test suites validating diagnostic range precision and formatting output.
- Verified by: Peer code review inspecting new diagnostic structures and formatting rules.
- Violation handling: Continuous integration failure on unapproved range representations or compilation errors.
- Violation handling: Code review rejection for any diagnostic or formatting logic that bypasses TextRange.
- Exception process: Submit an architectural exception request detailing the rationale for using alternative range representations.
- Exception process: Obtain formal sign-off from the formatting core engineering leads prior to merging.
</enforcement>
