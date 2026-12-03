---
version: 2
name: cross-cutting-process-exitcode-adoption-process-termin-ca47
description: "std::process::ExitCode Adoption for Process Termination: Subcommand Entrypoints Map Internal Domain Results"
metadata:
  actual:
    adr_id: ca475ad0-ce4f-4b12-b22e-726fa6172d38
    status: accepted
    candidate_group_id: 24956f6f-c342-46af-9b72-edfef4ca3979
    evidence:
      source: deep
  scope:
    root: crates/ruff_dev
    paths:
      - src/**
---

# std::process::ExitCode Adoption for Process Termination: Subcommand Entrypoints Map Internal Domain Results

Scope: applies to `crates/ruff_dev/src/**`.

These rules are ALWAYS ACTIVE for:
- Top-level command entrypoints and developer subcommand handlers responsible for returning process exit status.
- CLI execution interfaces that adapt internal command results to operating system process statuses.

### Rules

- **R-CA475AD0-001** SHOULD: Subcommand entrypoints SHOULD map internal domain results and diagnostic errors into structured std::process::ExitCode values at the public interface boundary.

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
