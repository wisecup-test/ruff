---
version: 2
name: cross-cutting-process-exitcode-adoption-process-termin-45a6
description: "std::process::ExitCode Adoption for Process Termination: When Integrating Dependencies That Govern Process"
metadata:
  actual:
    adr_id: 45a6b132-02b9-412b-864d-20a750ce1f59
    status: accepted
    candidate_group_id: 24956f6f-c342-46af-9b72-edfef4ca3979
    evidence:
      source: deep
  scope:
    root: crates/ruff_dev
    paths:
      - src/**
---

# std::process::ExitCode Adoption for Process Termination: When Integrating Dependencies That Govern Process

Scope: applies to `crates/ruff_dev/src/**`.

These rules are ALWAYS ACTIVE for:
- Top-level command entrypoints and developer subcommand handlers responsible for returning process exit status.
- CLI execution interfaces that adapt internal command results to operating system process statuses.

### Rules

- **R-45A6B132-001** MUST: When integrating dependencies that govern process execution or command handling, developers MUST inspect the repository dependency manifest and lock artifact to resolve the exact locked version.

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
