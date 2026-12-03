---
version: 2
name: cross-cutting-printer-sourcemapgeneration-adoption-for-14e0
description: "ruff_formatter::printer::SourceMapGeneration Adoption: Formatting Modules Requiring Source Coordinate Tracking"
metadata:
  actual:
    adr_id: 14e08494-cab2-41a5-a6eb-beb808b54654
    status: accepted
    candidate_group_id: 61df4831-2c08-4a0d-bcc5-632b28d142e2
    evidence:
      source: deep
  scope:
    root: crates/ruff_python_formatter
    paths:
      - src/**
---

# ruff_formatter::printer::SourceMapGeneration Adoption: Formatting Modules Requiring Source Coordinate Tracking

Scope: applies to `crates/ruff_python_formatter/src/**`.

These rules are ALWAYS ACTIVE for:
- Code formatting modules and range formatting routines that invoke the shared printer pipeline.
- Transformations that generate or track source coordinate mappings during token emission.

### Rules

- **R-14E08494-001** MUST: Formatting modules requiring source coordinate tracking MUST adopt ruff_formatter::printer::SourceMapGeneration to configure printer source map emission.

### Verify

- Discover the workspace build and test execution runner from project configuration and run all unit tests targeting the formatting modules.
- Execute the repository code quality and static analysis verification suite to confirm compliance with printer module API contracts.

**Accept when:**

- All formatting test suites execute successfully with clean exit status.
- Static analysis confirms all source map configurations strictly utilize ruff_formatter::printer::SourceMapGeneration without undefined references or type errors.

<enforcement>
Claude Code MUST NOT skip or defer verification.
- Verified by: Continuous integration test passes and static analysis checks.
- Verified by: Architectural peer review of all pull requests modifying printer integration or formatting passes.
- Violation handling: Pull requests introducing ad-hoc source map tracking or bypassing SourceMapGeneration will fail review and require refactoring to use the shared abstraction.
- Exception process: Architectural exceptions require formal RFC review and approval by the core maintainers detailing why the shared printer contract cannot support the use case.
</enforcement>
