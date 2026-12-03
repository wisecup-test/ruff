---
version: 2
name: cross-cutting-metadata-python-version-supportedpythonv-57bf
description: "Adoption of ty_project::metadata::python_version::SupportedPythonVersion for Project Runtime Versioning: Configuration Structures Real World Benchmark Projects"
metadata:
  actual:
    adr_id: 57bfb870-15c4-40e2-ba5b-29b1ad21a6e7
    status: accepted
    candidate_group_id: 484a43bc-1de8-42f6-baf0-6efae46ce8d2
    evidence:
      source: deep
  scope:
    root: crates/ruff_benchmark
    paths:
      - benches/**
      - src/**
---

# Adoption of ty_project::metadata::python_version::SupportedPythonVersion for Project Runtime Versioning: Configuration Structures Real World Benchmark Projects

Scope: applies to `crates/ruff_benchmark/benches/**`, `crates/ruff_benchmark/src/**`.

These rules are ALWAYS ACTIVE for:
- Benchmarking suites, module resolution harnesses, and project configuration runners that specify target language runtime environments.
- Workspace modules that load, deserialize, or validate project metadata.

### Rules

- **R-57BFB870-001** SHOULD: Configuration structures for real-world benchmark projects that parse external runtime target declarations SHOULD derive deserialization contracts directly mapping into ty_project::metadata::python_version::SupportedPythonVersion.

### Verify

- Discover the project build and benchmark runner scripts from the repository manifest, then execute the benchmark suite to verify typed metadata compatibility.
- Execute repository static analysis and type verification tasks using the project build system to ensure all references to SupportedPythonVersion conform to type signatures.

**Accept when:**

- All benchmark harnesses and project test runners compile without type errors using ty_project::metadata::python_version::SupportedPythonVersion.
- Benchmark execution completes successfully and validates target environment constraints without runtime parsing failures.

<enforcement>
Claude Code MUST NOT skip or defer verification.
- Verified by: Continuous integration test execution and automated compile-time type verification.
- Verified by: Pull request code reviews examining imports in benchmark and project configuration modules.
- Violation handling: Pull requests introducing raw string or integer version comparisons in benchmark configurations will be blocked during code review.
- Violation handling: Compilation or test failures in continuous integration pipelines will prevent merging non-compliant changes.
- Exception process: Submit an architectural proposal detailing why raw version manipulation is strictly necessary, subject to engineering lead approval.
</enforcement>
