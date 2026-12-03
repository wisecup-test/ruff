---
version: 2
name: 3d512440-58fc-4453-a7a2-6a7189075a31-pretty-assertions-strcomparison-adoption-for-generated-artifact-drift-verification-consumers-locate-repository-dependency-manifest-resolve
description: "pretty_assertions::StrComparison Adoption for Generated Artifact Drift Verification: Consumers Locate Repository Dependency Manifest Resolve"
metadata:
  actual:
    adr_id: 3d512440-58fc-4453-a7a2-6a7189075a31
    status: accepted
    candidate_group_id: 210caca3-7ba5-47cb-a0f4-e54e33f28e70
    evidence:
      source: deep
  scope:
    root: crates/ruff_dev
    paths:
      - src/**
---

# pretty_assertions::StrComparison Adoption for Generated Artifact Drift Verification: Consumers Locate Repository Dependency Manifest Resolve

Date: 2025-05-18
Deciders: Detection Pipeline (automated)

## Scope Paths

Root: `crates/ruff_dev`

Applies to:
- `src/**`

## Context

- Automated code generators emit source files, reference schemas, and documentation from central definitions.
- Discrepancies between checked-in artifacts and freshly generated contents must be caught during regression testing before changes merge.
- Standard assertion mechanisms print unstructured text dumps that obscure minute divergences in large documents or schemas.
- Development suites across multiple generation modules standardize on pretty_assertions::StrComparison to yield granular visual diffs.

## Problem Statement

Code generation suites maintain derived schemas and documentation in repository source trees. When upstream definitions change without regenerating committed targets, regression tests must detect drift. However, default equality assertions output massive raw text blocks where finding single-line discrepancies in large multi-kilobyte files is prohibitive, hindering rapid diagnosis of schema and documentation mismatches during automated testing.

## Decision

- **R-3D512440-001** MUST: Consumers MUST locate the repository dependency manifest and resolve the exact locked version of pretty_assertions from the repository lock artifact prior to invoking or updating assertion calls.

## Policy Block

In scope:

- All automated verification tests checking adherence between generated assets and committed repository files
- Modules providing code generation, schema generation, and command-line reference emission

Out of scope:

- Runtime production code executing outside development and testing harnesses
- Primitive scalar assertions that do not involve multiline string comparisons

Exceptions:

- **EXC-20-001** Test assertions compare non-text binary buffers or structured data objects directly without serializing to string format
  Approval: Code review approval from module maintainers
  Documentation: Inline test documentation specifying why structured equality is preferred over string diffing

## Rationale

- Granular string difference comparison via pretty_assertions::StrComparison reduces developer debugging time by highlighting exact character and line differences in large generated text files.
- Consistent adoption across code generation modules creates uniform failure reporting across schemas, reference docs, and rule definitions.
- Isolating read-only check modes ensures automated testing identifies drift without inadvertently modifying committed source files.

## Consequences

Positive:

- Immediate visibility into exact line-level differences when generated files drift from source definitions.
- Consistent test failure diagnosis experience across all generator test suites.
- Prevention of accidental artifact overwrites during automated test suite execution.

Negative:

- Additional test dependency overhead for the development and testing workspace.
- Higher compute cost when rendering complex diffs on extremely large textual outputs during test failures.

## Alternatives

- Standard built-in equality assertions without specialized string diffing (rejected)
  Rejected because: Standard equality assertions dump entire multiline strings into terminal output upon failure, making single-character or single-line differences in multi-page files nearly impossible to locate.
  When valid: Small, single-line string comparisons where visual diff formatting is unnecessary.
- External shell diff utility invocations in test scripts (rejected)
  Rejected because: Spawning external process utilities introduces platform portability issues and external execution environment dependencies.
  When valid: Standalone shell-based validation pipelines executing outside language-native test harnesses.

## Risks

- Terminal color or escape sequence discrepancies across varied continuous integration environments when formatting string diffs.
  Mitigation: Rely on standard text diff output modes that degrade gracefully when terminal color support is absent.
  Owner: Engineering Team
- Performance degradation if diffing excessively large generated assets during assertion failures.
  Mitigation: Bound comparison payloads and retain focused generation modules per asset category.
  Owner: Engineering Team

## Implementation Notes

- DISCOVERY POLICY (MANDATORY): This ADR omits all tool names, file names, commands, package managers, and version numbers. The consumer MUST derive them from the project repository.

LOCK-VERSION GROUNDING (MANDATORY) — before writing code that uses a versioned library, execute in order:
1. Find the dependency manifest in the repo. It declares ranges, not installed versions.
2. Identify the build tool from the manifest.
3. Inspect the repository lock or resolution artifact to determine the exact resolved version. This artifact is authoritative; build-tool output only verifies the active environment matches it.
4. Look up the official documentation, changelog, or public API reference for that exact version. Do not use training-data recall — fetch or search the public internet for version-specific docs.
5. Confirm every API, class, or function you will call exists in that exact version's documentation before using it.
6. For version-sensitive behavior, re-run steps 3-5 per dependency at point of use.
- Locate the workspace testing utilities and dependency declarations to import pretty_assertions::StrComparison into test scope.
- Structure generator entrypoints to accept an execution mode flag separating read-only inspection from in-place asset writing.

## Continuation Context

Verify commands:

- Discover the project test runner configuration from repository manifests and execute the test suite targeting the code generation modules.
- Discover the repository build artifact scripts and run the verification pass that asserts generated schemas and references match committed versions.

Accept when:

- All code generation module tests execute in check mode and pass without reporting assertion divergences.
- Intentionally introducing a character divergence in a generated asset produces a legible line diff via pretty_assertions::StrComparison during test execution.

## Enforcement

- Verified by: Continuous integration test jobs running the repository test suite on every pull request.
- Verified by: Peer code review confirming generator modules include check-mode regression tests.
- Violation handling: Continuous integration failure blocking pull request merges when generated assets diverge from committed code.
- Violation handling: Review rejection requiring adoption of pretty_assertions::StrComparison for multiline string checks.
- Exception process: Document rationale in pull request review and obtain approval from repository maintainers for alternative assertion utilities.
