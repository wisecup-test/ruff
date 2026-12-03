---
version: 2
name: cross-cutting-server-task-scheduling-infrastructure-wo-4973
description: "Adoption of ruff_db Stack Configuration in Server Worker Thread Pools: Server Task Scheduling Infrastructure Worker Thread"
metadata:
  actual:
    adr_id: 49730053-000a-43d9-8cf8-9a7c3a4adf22
    status: accepted
    candidate_group_id: 187ca5e6-b652-4999-af7b-dfe0329af780
    evidence:
      source: deep
  scope:
    root: crates/ty_server
    paths:
      - src/server/**
---

# Adoption of ruff_db Stack Configuration in Server Worker Thread Pools: Server Task Scheduling Infrastructure Worker Thread

Scope: applies to `crates/ty_server/src/server/**`.

These rules are ALWAYS ACTIVE for:
- Server scheduling subsystems and background thread pool components spawning threads for database queries and compiler task execution.

### Rules

- **R-49730053-001** MUST: Server task scheduling infrastructure and worker thread pool dispatchers MUST configure worker thread stack allocations using ruff_db::STACK_SIZE to guarantee uniform stack capacity for recursive database operations.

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
