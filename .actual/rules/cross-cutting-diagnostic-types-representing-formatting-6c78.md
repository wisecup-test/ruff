---
version: 2
name: cross-cutting-diagnostic-types-representing-formatting-6c78
description: "ruff_text_size Adoption for Source Text Range Representation: Diagnostic Types Representing Formatting Syntax Errors"
metadata:
  actual:
    adr_id: 6c7871a6-6042-41c7-a728-0f177897e7bd
    status: accepted
    candidate_group_id: 701daf05-e96c-44bb-b874-0f609619ccd1
    evidence:
      source: deep
  scope:
    root: crates/ruff_formatter
    paths:
      - src/**
---

# ruff_text_size Adoption for Source Text Range Representation: Diagnostic Types Representing Formatting Syntax Errors

Scope: applies to `crates/ruff_formatter/src/**`.

These rules are ALWAYS ACTIVE for:
- Formatting pipeline modules handling source code ranges or text slicing.
- Diagnostic error structures that communicate source positions and syntax failures.

### Rules

- **R-6C7871A6-001** MUST: Diagnostic types representing formatting or syntax errors MUST store source positions using TextRange rather than primitive integer offset pairs.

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
