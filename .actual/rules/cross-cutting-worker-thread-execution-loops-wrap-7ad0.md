---
version: 2
name: cross-cutting-worker-thread-execution-loops-wrap-7ad0
description: "Adoption of ruff_db Stack Configuration in Server Worker Thread Pools: Worker Thread Execution Loops Wrap Bodies"
metadata:
  actual:
    adr_id: 7ad02cc4-e7b3-4a9e-a4cf-07c81fdec263
    status: accepted
    candidate_group_id: 187ca5e6-b652-4999-af7b-dfe0329af780
    evidence:
      source: deep
  scope:
    root: crates/ty_server
    paths:
      - src/server/**
---

# Adoption of ruff_db Stack Configuration in Server Worker Thread Pools: Worker Thread Execution Loops Wrap Bodies

Scope: applies to `crates/ty_server/src/server/**`.

These rules are ALWAYS ACTIVE for:
- Server scheduling subsystems and background thread pool components spawning threads for database queries and compiler task execution.

### Rules

- **R-7AD02CC4-001** MUST: Worker thread execution loops MUST wrap thread execution bodies with std::panic::AssertUnwindSafe to isolate task-level panics and prevent uncontained unwind cascades.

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
