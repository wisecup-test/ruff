---
version: 2
name: cross-cutting-formatting-traversal-rules-not-emit-ecc8
description: "tracing Observability Instrumentation: Formatting Traversal Rules Not Emit Tracing"
metadata:
  actual:
    adr_id: ecc8e05a-8447-4e57-831e-9f4d21a1ffcd
    status: accepted
    candidate_group_id: aba5cbef-ff2a-4dd3-bcdd-49494607e143
    evidence:
      source: deep
  scope:
    root: crates/ruff_python_formatter
    paths:
      - src/**
---

# tracing Observability Instrumentation: Formatting Traversal Rules Not Emit Tracing

Scope: applies to `crates/ruff_python_formatter/src/**`.

These rules are ALWAYS ACTIVE for:
- Range-restricted code formatting and boundary-level diagnostic instrumentation.
- Subsystems where selective execution tracing is required for debugging span calculations.

### Rules

- **R-ECC8E05A-001** MUST_NOT: Formatting traversal rules MUST NOT emit tracing diagnostic events inside tight node formatting loops unless explicitly filtered by diagnostic level guards.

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
