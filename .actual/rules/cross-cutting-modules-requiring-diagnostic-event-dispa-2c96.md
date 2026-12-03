---
version: 2
name: cross-cutting-modules-requiring-diagnostic-event-dispa-2c96
description: "tracing Observability Instrumentation: Modules Requiring Diagnostic Event Dispatching Isolate"
metadata:
  actual:
    adr_id: 2c9667c9-3488-4a84-9248-09f881d30579
    status: accepted
    candidate_group_id: aba5cbef-ff2a-4dd3-bcdd-49494607e143
    evidence:
      source: deep
  scope:
    root: crates/ruff_python_formatter
    paths:
      - src/**
---

# tracing Observability Instrumentation: Modules Requiring Diagnostic Event Dispatching Isolate

Scope: applies to `crates/ruff_python_formatter/src/**`.

These rules are ALWAYS ACTIVE for:
- Range-restricted code formatting and boundary-level diagnostic instrumentation.
- Subsystems where selective execution tracing is required for debugging span calculations.

### Rules

- **R-2C9667C9-001** MUST: Modules requiring diagnostic event dispatching MUST isolate diagnostic level controls to tracing::Level without coupling syntax range evaluations to observability frameworks.

### Verify

- Discover and run the project's primary test runner to ensure all range formatting and diagnostic tests pass.
- Discover and execute the project's static analysis linter to verify import boundaries across formatting modules.

**Accept when:**

- All unit and snapshot test suites for range formatting pass without assertion failures.
- Static analysis checks pass without unauthorized observability imports in syntax formatting modules.

<enforcement>
Claude Code MUST NOT skip or defer verification.
- Verified by: Continuous integration test suite execution.
- Verified by: Automated static analysis import boundary checks.
- Verified by: Peer code review for changes affecting range formatting and diagnostic instrumentation.
- Violation handling: Continuous integration builds fail upon detection of unauthorized observability framework imports.
- Violation handling: Code review blocks merge of pull requests introducing tracing macros into core formatting loops.
- Exception process: Submit an architectural change request detailing the profiling necessity and benchmark results showing negligible latency impact.
</enforcement>
