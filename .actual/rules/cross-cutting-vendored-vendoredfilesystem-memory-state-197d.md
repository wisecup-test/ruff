---
version: 2
name: cross-cutting-vendored-vendoredfilesystem-memory-state-197d
description: "ruff_db::vendored::VendoredFileSystem In-Memory State Consistency Verification: Bundled Byte Archives Backing Virtual File"
metadata:
  actual:
    adr_id: 197d1b2e-c289-41a5-ab37-902414e15328
    status: accepted
    candidate_group_id: 00ff54f7-24e9-4aa8-a344-267891efc3cb
    evidence:
      source: deep
  scope:
    root: crates/ty_vendored
    paths:
      - src/**
---

# ruff_db::vendored::VendoredFileSystem In-Memory State Consistency Verification: Bundled Byte Archives Backing Virtual File

Scope: applies to `crates/ty_vendored/src/**`.

These rules are ALWAYS ACTIVE for:
- Test suites governing modules that wrap, embed, or expose ruff_db::vendored::VendoredFileSystem.
- Modules responsible for packaging and compiling vendored stubs into in-memory data structures.

### Rules

- **R-197D1B2E-001** SHOULD: Bundled byte archives backing virtual file systems SHOULD be verified by decompressing sample stubs and checking for signature content strings.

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
