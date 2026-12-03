---
version: 2
name: cross-cutting-engineering-teams-discover-project-depen-045d
description: "Adoption of ruff_python_ast for Semantic AST Representation and Syntax Traversal: Engineering Teams Discover Project Dependency Manifest"
metadata:
  actual:
    adr_id: 045d11e6-109c-4122-a1db-68f929767c13
    status: accepted
    candidate_group_id: 5974bcec-5602-4852-b6a0-161247e6e092
    evidence:
      source: deep
  scope:
    root: crates/ty_ide
    paths:
      - src/**
---

# Adoption of ruff_python_ast for Semantic AST Representation and Syntax Traversal: Engineering Teams Discover Project Dependency Manifest

Scope: applies to `crates/ty_ide/src/**`.

These rules are ALWAYS ACTIVE for:
- Syntax analysis and AST traversal within IDE feature components
- Call hierarchy construction, reference resolution, and navigation queries requiring AST inspection
- Token-level boundary detection and identifier matching across source files

### Rules

- **R-045D11E6-001** MUST: Engineering teams MUST discover the project dependency manifest and inspect the authoritative lock artifact to verify the exact resolved version of ruff_python_ast before authoring or modifying syntax traversal routines.

### Verify

- Discover and run the project static analysis and test suite using the project build system.
- Execute the workspace test runner to validate snapshot regression tests across syntax and IDE modules.

**Accept when:**

- All IDE queries utilizing ruff_python_ast compile cleanly with zero type errors across the workspace.
- All snapshot and unit tests for call hierarchy and reference resolution pass without regression.

<enforcement>
Claude Code MUST NOT skip or defer verification.
- Verified by: Automated test suites and static analysis in continuous integration pipelines
- Verified by: Peer review verification on pull requests modifying syntax traversal or IDE query logic
- Violation handling: Continuous integration failures block merging of code introducing custom AST parsing or unapproved token representations
- Violation handling: Reviewers request refactoring to adhere to ruff_python_ast APIs during code review
- Exception process: Exceptions require architecture team review and documented justification for why ruff_python_ast primitives cannot satisfy requirements.
</enforcement>
