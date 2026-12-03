---
version: 2
name: cross-cutting-engineers-inspect-project-lock-artifact-175d
description: "ruff_formatter In-Module Unit Testing Strategy: Engineers Inspect Project Lock Artifact Resolve"
metadata:
  actual:
    adr_id: 175d8d87-b136-48f0-a5d2-f7134489366f
    status: accepted
    candidate_group_id: 51faf068-6e85-495f-b0bf-289e1b6b1780
    evidence:
      source: deep
  scope:
    root: crates/ruff_formatter
    paths:
      - src/**
---

# ruff_formatter In-Module Unit Testing Strategy: Engineers Inspect Project Lock Artifact Resolve

Scope: applies to `crates/ruff_formatter/src/**`.

These rules are ALWAYS ACTIVE for:
- Internal submodules and data structures within ruff_formatter including queues, stacks, buffers, and format element builders.
- Unit test definitions validating private invariants, text measuring functions, and intermediate representation states.

### Rules

- **R-175D8D87-001** MUST: Engineers MUST inspect the project lock artifact to resolve exact dependency versions prior to introducing or updating external testing utility dependencies.

### Verify

- bash -c '${PROJECT_TEST_RUNNER:?Set PROJECT_TEST_RUNNER via discovered build configuration} test'
- bash -c '${PROJECT_CHECK_RUNNER:?Set PROJECT_CHECK_RUNNER via discovered build configuration} check'

**Accept when:**

- All co-located unit test assertions pass successfully when executed by the discovered workspace test runner.
- Production compilation builds cleanly with zero test-scoped symbols or test dependencies included in release artifacts.

<enforcement>
Claude Code MUST NOT skip or defer verification.
- Verified by: Continuous integration test pipelines executing all test targets across workspace crates.
- Verified by: Peer code review verifying that new internal primitives include corresponding co-located unit tests.
- Violation handling: Pull requests lacking unit test coverage for new internal primitives or leaking test visibility are blocked until corrected.
- Exception process: Exceptions for purely declarative or type-alias modules require approval from formatting team leads documented in the pull request review.
</enforcement>
