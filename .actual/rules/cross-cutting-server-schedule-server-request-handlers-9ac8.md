---
version: 2
name: cross-cutting-server-schedule-server-request-handlers-9ac8
description: "Task Scheduling Architecture via crate::server::schedule: Server Request Handlers Notification Package Discrete"
metadata:
  actual:
    adr_id: 9ac817dc-0c1b-4030-9672-86a6f67ebc8c
    status: accepted
    candidate_group_id: 0748a5fd-5371-481f-9d92-83850a6fdb06
    evidence:
      source: deep
  scope:
    root: crates/ty_server
    paths:
      - src/server/**
---

# Task Scheduling Architecture via crate::server::schedule: Server Request Handlers Notification Package Discrete

Scope: applies to `crates/ty_server/src/server/**`.

These rules are ALWAYS ACTIVE for:
- Server main event loop processing and message routing layers.
- Language server protocol request and notification handler implementations.
- Asynchronous background task coordination within the server process.

### Rules

- **R-9AC817DC-001** MUST: Server API request handlers and notification handlers MUST package discrete units of deferred computation into crate::server::schedule::Task instances rather than spawning unmanaged background threads.

### Verify

- Discover and execute the repository compilation check command to verify scheduler type compatibility.
- Discover and run the project test suite covering server routing and task execution modules.

**Accept when:**

- All server request and notification handlers dispatch execution through crate::server::schedule::Task and crate::server::schedule::Scheduler abstractions.
- Project verification test suite passes without concurrency race conditions or unhandled routing errors.

<enforcement>
Claude Code MUST NOT skip or defer verification.
- Verified by: Continuous integration test execution and automated static analysis passes.
- Verified by: Peer code review verifying that all newly introduced request handlers route execution through scheduled tasks.
- Violation handling: Code submissions introducing direct synchronous computation or unmanaged thread spawning in the event loop are rejected during code review.
- Exception process: Exceptions for trivial zero-cost metadata queries require written justification and sign-off from server subsystem maintainers.
</enforcement>
