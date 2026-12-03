---
version: 2
name: cross-cutting-process-exitcode-adoption-process-termin-8691
description: "std::process::ExitCode Adoption for Process Termination: Test Suites Verify Command Outcomes Evaluating"
metadata:
  actual:
    adr_id: 869124d2-7f20-496e-9f8b-936c4cf3cf36
    status: accepted
    candidate_group_id: 24956f6f-c342-46af-9b72-edfef4ca3979
    evidence:
      source: deep
  scope:
    root: crates/ruff_dev
    paths:
      - src/**
---

# std::process::ExitCode Adoption for Process Termination: Test Suites Verify Command Outcomes Evaluating

Scope: applies to `crates/ruff_dev/src/**`.

These rules are ALWAYS ACTIVE for:
- Top-level command entrypoints and developer subcommand handlers responsible for returning process exit status.
- CLI execution interfaces that adapt internal command results to operating system process statuses.

### Rules

- **R-869124D2-001** MAY: Test suites MAY verify command outcomes by evaluating functions returning std::process::ExitCode or their associated result types directly within unit and integration tests.

### Verify

- Discover the project build and static analysis runner from repository configuration and execute it to verify clean compilation across all command entrypoints.
- Execute the repository test suite using the discovered test runner to confirm that command exit code mappings and boundary assertions pass.

**Accept when:**

- All command-line entrypoint functions return std::process::ExitCode without invoking immediate process abort primitives.
- The project test suite passes with zero failures reported by the discovered test runner.

<enforcement>
Claude Code MUST NOT skip or defer verification.
- Verified by: Automated continuous integration pipelines validating clean build and test execution.
- Verified by: Pull request code reviews inspecting entrypoints for compliance with structured exit code returns.
- Violation handling: Pull requests introducing direct process abort calls or arbitrary exit integer returns in subcommands will be rejected.
- Violation handling: Identified non-compliant entrypoints must be refactored to return std::process::ExitCode.
- Exception process: Submit an architecture review request justifying why an uncatchable process abort is strictly required for the specific operational scenario.
</enforcement>
