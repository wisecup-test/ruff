---
version: 2
name: cross-cutting-vendored-vendoredfilesystem-memory-state-0eec
description: "ruff_db::vendored::VendoredFileSystem In-Memory State Consistency Verification: Each Path Discovered During Traversal Test"
metadata:
  actual:
    adr_id: 0eec49da-d503-4eb8-9c39-92871dac73dc
    status: accepted
    candidate_group_id: 00ff54f7-24e9-4aa8-a344-267891efc3cb
    evidence:
      source: deep
  scope:
    root: crates/ty_vendored
    paths:
      - src/**
---

# ruff_db::vendored::VendoredFileSystem In-Memory State Consistency Verification: Each Path Discovered During Traversal Test

Scope: applies to `crates/ty_vendored/src/**`.

These rules are ALWAYS ACTIVE for:
- Test suites governing modules that wrap, embed, or expose ruff_db::vendored::VendoredFileSystem.
- Modules responsible for packaging and compiling vendored stubs into in-memory data structures.

### Rules

- **R-0EEC49DA-001** MUST: For each path discovered during traversal, test assertions MUST verify that exists returns true on the virtual file system instance and that directory metadata attributes match the underlying physical entry kind.

### Verify

- Discover the workspace test execution script or configuration from the repository manifest and execute the unit test suite targeting vendored file system modules.
- Discover and run the project static verification and linting commands to ensure test modules meet codebase hygiene guidelines.

**Accept when:**

- All unit tests exercising virtual file system consistency and byte payload integrity pass without panics or assertion errors.
- The vendored file system test suite validates complete coverage over all on-disk vendor entries without skipped iterations.

<enforcement>
Claude Code MUST NOT skip or defer verification.
- Verified by: Automated continuous integration pipeline running test suites on every pull request.
- Verified by: Mandatory peer code review for changes affecting vendored directories or virtual file system definitions.
- Violation handling: Pull request checks fail automatically if virtual file system consistency tests fail.
- Violation handling: Inconsistent or desynchronized stubs must be re-vendored and re-tested before merge approval.
- Exception process: Any intentional deviation or stub omission requires documented justification and explicit approval from the core architecture team.
</enforcement>
