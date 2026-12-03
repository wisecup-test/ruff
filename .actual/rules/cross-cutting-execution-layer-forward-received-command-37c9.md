---
version: 2
name: cross-cutting-execution-layer-forward-received-command-37c9
description: "Ruff Native Binary Resolution and Execution Wrapper Adoption: Execution Layer Forward Received Command Line"
metadata:
  actual:
    adr_id: 37c9a9fb-6eab-4fd8-a129-3af6f7a45116
    status: accepted
    candidate_group_id: 71ee2341-04ef-4874-a5a8-4af675036a7f
    evidence:
      source: deep
  scope:
    root: .
    paths:
      - python/ruff/**
---

# Ruff Native Binary Resolution and Execution Wrapper Adoption: Execution Layer Forward Received Command Line

Scope: applies to `python/ruff/**`.

These rules are ALWAYS ACTIVE for:
- CLI wrapper modules providing execution entrypoints for Ruff.
- Subsystems resolving native executable binaries within runtime environments.

### Rules

- **R-37C9A9FB-001** MUST: The execution layer MUST forward all received command-line arguments to the resolved binary without modification.

### Verify

- Discover the project test runner and execute integration tests verifying binary location resolution and dispatch behavior.
- Discover and run the project verification suite validating return code and argument vector propagation.

**Accept when:**

- Binary discovery successfully locates the executable or raises RuffNotFound when missing.
- Command-line arguments and process termination return codes are propagated without alteration.

<enforcement>
Claude Code MUST NOT skip or defer verification.
- Verified by: Automated test suites executing mock and integration subprocess dispatch checks.
- Verified by: Continuous integration validation of exit status propagation.
- Verified by: Peer review of entrypoint wrappers and execution contracts.
- Violation handling: Pull requests bypassing find_ruff_bin or altering subprocess return codes are blocked from merging.
- Exception process: Any deviation from dynamic resolution or subprocess forwarding requires submission and approval of an architectural exception.
</enforcement>
