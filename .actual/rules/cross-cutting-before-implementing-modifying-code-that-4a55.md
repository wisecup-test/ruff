---
version: 2
name: cross-cutting-before-implementing-modifying-code-that-4a55
description: "display_list Internal Module Adoption for Terminal Snippet Rendering: Before Implementing Modifying Code That Interacts"
metadata:
  actual:
    adr_id: 4a55b654-a8db-463d-9bf9-4b2d8b495eb8
    status: accepted
    candidate_group_id: 3ca884e5-33cc-4deb-a92a-577e2c6ddf34
    evidence:
      source: deep
  scope:
    root: crates/ruff_annotate_snippets
    paths:
      - src/renderer/**
---

# display_list Internal Module Adoption for Terminal Snippet Rendering: Before Implementing Modifying Code That Interacts

Scope: applies to `crates/ruff_annotate_snippets/src/renderer/**`.

These rules are ALWAYS ACTIVE for:
- Rendering diagnostic code snippets, annotations, margins, and source highlights destined for terminal or text output.
- Formatting pipelines supporting multiple output variations such as plain text, styled ANSI text, and anonymized line numbers.

### Rules

- **R-4A55B654-001** MUST: Before implementing or modifying code that interacts with versioned external layout dependencies, developers MUST discover the workspace dependency manifest and verify the resolved version within the repository lock artifact.

### Verify

- Discover the workspace build and test execution scripts from repository configuration files and run all test targets covering snippet rendering modules.
- Locate the project linter and static verification commands to confirm compliance with module visibility and formatting contracts across renderer components.

**Accept when:**

- All unit and integration tests covering the intermediate display list generation and rendering backends pass without errors.
- Static analysis and lint checks verify that direct snippet rendering bypasses do not exist in renderer entry points.
- Rendering outputs accurately match expected terminal column widths across multi-column and wide-character test fixtures.

<enforcement>
Claude Code MUST NOT skip or defer verification.
- Verified by: Automated continuous integration test suites validating snippet rendering outputs against snapshot fixtures.
- Verified by: Static analysis rules and peer architectural reviews verifying that rendering entry points consume intermediate display list structures.
- Violation handling: Pull requests introducing direct emission from snippet messages to output streams without using the display list representation must be rejected.
- Violation handling: Code review feedback must require refactoring formatting logic into intermediate display list elements before merging.
- Exception process: Submit an architectural change proposal detailing why intermediate display list generation cannot meet specific throughput or structural rendering constraints.
- Exception process: Obtain formal sign-off from the tooling architecture review team before implementing any direct bypass to terminal formatting.
</enforcement>
