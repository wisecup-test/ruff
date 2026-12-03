---
version: 2
name: cross-cutting-runtime-wrapper-dynamically-resolve-ruff-5039
description: "Ruff Native Binary Resolution and Execution Wrapper Adoption: Runtime Wrapper Dynamically Resolve Ruff Executable"
metadata:
  actual:
    adr_id: 5039a806-bcd0-425d-b0b4-76272763e69c
    status: accepted
    candidate_group_id: 71ee2341-04ef-4874-a5a8-4af675036a7f
    evidence:
      source: deep
  scope:
    root: .
    paths:
      - python/ruff/**
---

# Ruff Native Binary Resolution and Execution Wrapper Adoption: Runtime Wrapper Dynamically Resolve Ruff Executable

Scope: applies to `python/ruff/**`.

These rules are ALWAYS ACTIVE for:
- CLI wrapper modules providing execution entrypoints for Ruff.
- Subsystems resolving native executable binaries within runtime environments.

### Rules

- **R-5039A806-001** MUST: The runtime wrapper MUST dynamically resolve the Ruff executable via find_ruff_bin rather than relying on hardcoded filesystem paths.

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
