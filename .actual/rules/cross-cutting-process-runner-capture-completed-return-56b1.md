---
version: 2
name: cross-cutting-process-runner-capture-completed-return-56b1
description: "Ruff Native Binary Resolution and Execution Wrapper Adoption: Process Runner Capture Completed Return Code"
metadata:
  actual:
    adr_id: 56b14c84-4eb8-4eae-abe3-b5ff5da5eb57
    status: accepted
    candidate_group_id: 71ee2341-04ef-4874-a5a8-4af675036a7f
    evidence:
      source: deep
  scope:
    root: .
    paths:
      - python/ruff/**
---

# Ruff Native Binary Resolution and Execution Wrapper Adoption: Process Runner Capture Completed Return Code

Scope: applies to `python/ruff/**`.

These rules are ALWAYS ACTIVE for:
- CLI wrapper modules providing execution entrypoints for Ruff.
- Subsystems resolving native executable binaries within runtime environments.

### Rules

- **R-56B14C84-001** MUST: The process runner MUST capture the completed process return code and propagate it directly to the host runtime exit handler.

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
