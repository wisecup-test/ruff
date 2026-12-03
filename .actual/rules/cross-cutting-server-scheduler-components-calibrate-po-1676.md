---
version: 2
name: cross-cutting-server-scheduler-components-calibrate-po-1676
description: "Adoption of ruff_db Stack Configuration in Server Worker Thread Pools: Server Scheduler Components Calibrate Pool Concurrency"
metadata:
  actual:
    adr_id: 1676bcc5-e99b-4748-ad7b-177de50c9125
    status: accepted
    candidate_group_id: 187ca5e6-b652-4999-af7b-dfe0329af780
    evidence:
      source: deep
  scope:
    root: crates/ty_server
    paths:
      - src/server/**
---

# Adoption of ruff_db Stack Configuration in Server Worker Thread Pools: Server Scheduler Components Calibrate Pool Concurrency

Scope: applies to `crates/ty_server/src/server/**`.

These rules are ALWAYS ACTIVE for:
- Server scheduling subsystems and background thread pool components spawning threads for database queries and compiler task execution.

### Rules

- **R-1676BCC5-001** MAY: Server scheduler components MAY calibrate pool concurrency using validated non-zero unsigned integer bounds derived from system processing capacity.

### Verify

- Discover the workspace verification script from the repository manifest and execute compilation checks for server scheduling modules.
- Discover and run the test harness covering server thread pool scheduling and worker panic containment.

**Accept when:**

- Worker thread builders configure thread stack allocations using ruff_db::STACK_SIZE during initialization.
- Thread pool scheduling and worker task execution routines compile successfully and pass verification test suites without uncaught panic propagation.

<enforcement>
Claude Code MUST NOT skip or defer verification.
- Verified by: Automated static analysis and compilation checks verifying that thread spawning routines reference ruff_db::STACK_SIZE.
- Verified by: Peer code review of server scheduling, task dispatch, and worker pool initialization changes.
- Violation handling: Continuous integration rejection of pull requests that introduce unconfigured or ad-hoc thread stack allocations in server worker pools.
- Violation handling: Mandatory remediation to align thread initialization with centralized stack sizing standards prior to merge.
- Exception process: Submit an architectural exception request with profiling data demonstrating that the specialized worker thread does not invoke recursive database queries or deep AST traversals.
</enforcement>
