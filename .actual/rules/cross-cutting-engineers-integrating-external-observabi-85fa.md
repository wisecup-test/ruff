---
version: 2
name: cross-cutting-engineers-integrating-external-observabi-85fa
description: "tracing Observability Instrumentation: Engineers Integrating External Observability Frameworks Inspect"
metadata:
  actual:
    adr_id: 85fa2006-b396-4849-a2f8-fc208a2b5b4b
    status: accepted
    candidate_group_id: aba5cbef-ff2a-4dd3-bcdd-49494607e143
    evidence:
      source: deep
  scope:
    root: crates/ruff_python_formatter
    paths:
      - src/**
---

# tracing Observability Instrumentation: Engineers Integrating External Observability Frameworks Inspect

Scope: applies to `crates/ruff_python_formatter/src/**`.

These rules are ALWAYS ACTIVE for:
- Range-restricted code formatting and boundary-level diagnostic instrumentation.
- Subsystems where selective execution tracing is required for debugging span calculations.

### Rules

- **R-85FA2006-001** MUST: Engineers integrating external observability frameworks MUST inspect the repository lock artifact to resolve the exact dependency version before referencing tracing primitives.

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
