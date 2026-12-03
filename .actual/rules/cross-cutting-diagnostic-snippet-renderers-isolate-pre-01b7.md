---
version: 2
name: cross-cutting-diagnostic-snippet-renderers-isolate-pre-01b7
description: "Adoption of anstyle for Diagnostic Output Styling: Diagnostic Snippet Renderers Isolate Presentation Styles"
metadata:
  actual:
    adr_id: 01b7e8d2-fcf6-43c1-9b2c-169292897c64
    status: accepted
    candidate_group_id: e2c1e4a5-353e-4382-b9e9-f2b36cc01d84
    evidence:
      source: deep
  scope:
    root: crates/ruff_annotate_snippets
    paths:
      - src/renderer/**
---

# Adoption of anstyle for Diagnostic Output Styling: Diagnostic Snippet Renderers Isolate Presentation Styles

Scope: applies to `crates/ruff_annotate_snippets/src/renderer/**`.

These rules are ALWAYS ACTIVE for:
- Diagnostic snippet rendering modules.
- Terminal output formatting components requiring styled text emission.

### Rules

- **R-01B7E8D2-001** MUST: Diagnostic snippet renderers MUST isolate presentation styles behind a dedicated stylesheet abstraction rather than embedding style definitions directly into output buffers.

### Verify

- Discover the repository build tool from the project manifest and execute the test suite governing the snippet renderer modules.
- Discover and run the project code verification and linting commands to confirm proper trait derivations and module interface adherence.

**Accept when:**

- All automated test suites covering styled buffer output and stylesheet formatting pass successfully without regressions.
- Static analysis and code review confirm terminal styling representations rely exclusively on anstyle::Style via stylesheet abstractions rather than raw escape sequences.

<enforcement>
Claude Code MUST NOT skip or defer verification.
- Verified by: Automated continuous integration build checks and comprehensive test suite runs.
- Verified by: Peer code reviews focused on module boundary enforcement and style abstraction compliance.
- Violation handling: Pull requests introducing direct terminal escape sequences or unapproved styling libraries will fail automated checks.
- Violation handling: Code violations must be refactored to consume styling definitions through the designated stylesheet structures.
- Exception process: Submit an architecture review request detailing why anstyle::Style is insufficient for the targeted rendering context.
- Exception process: Obtain formal approval from the architecture review group before introducing alternative styling constructs.
</enforcement>
