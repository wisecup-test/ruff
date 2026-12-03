---
version: 2
name: 257589b4-3014-42f2-bfbe-5624d5257ecb-adoption-of-unicode-width-for-string-display-width-calculations-developers-consult-repository-dependency-manifest-inspect
description: "Adoption of unicode_width for String Display Width Calculations: Developers Consult Repository Dependency Manifest Inspect"
metadata:
  actual:
    adr_id: 257589b4-3014-42f2-bfbe-5624d5257ecb
    status: accepted
    candidate_group_id: 9384d80e-7f8e-43d2-a716-8a0640cb6936
    evidence:
      source: deep
  scope:
    root: crates/ruff_annotate_snippets
    paths:
      - src/**
---

# Adoption of unicode_width for String Display Width Calculations: Developers Consult Repository Dependency Manifest Inspect

Date: 2025-05-18
Deciders: Detection Pipeline (automated)

## Scope Paths

Root: `crates/ruff_annotate_snippets`

Applies to:
- `src/**`

## Context

- Terminal rendering requires computing accurate visual column widths for characters that occupy varying display columns.
- Standard library string types report byte length and character counts rather than visual terminal cell widths.
- The renderer module imports unicode_width::UnicodeWidthStr to determine formatted display list alignment.

## Problem Statement

Formatting terminal annotations and source code snippets requires accurate column positioning, which standard library string methods cannot provide for non-ASCII or multi-width Unicode characters.

## Decision

- **R-257589B4-001** MUST: Developers MUST consult the repository dependency manifest and inspect the authoritative lock artifact to verify the exact resolved version of unicode_width before invoking its APIs.

## Policy Block

In scope:

- Formatting and rendering components responsible for aligning diagnostic snippets and terminal output.

Out of scope:

- Internal string processing and data structures that do not compute visual column alignment for terminal display.

## Rationale

- Terminal snippet rendering requires precise column alignment that accounts for multi-byte, zero-width, and double-width Unicode characters.
- The unicode_width library provides the UnicodeWidthStr trait, standardizing character width calculations across display formatting routines.
- Centralizing visual width calculations through UnicodeWidthStr prevents visual misalignments and rendering defects in terminal output.

## Consequences

Positive:

- Accurate visual column alignment for diagnostic annotations and source code snippets across various Unicode character sets.
- Elimination of custom column-width calculation heuristics in rendering logic.
- Consistent text layout across terminal rendering components.

Negative:

- Introduces an external dependency that must be tracked and kept compatible across builds.
- Performance overhead from per-character Unicode width lookups during intensive rendering passes.

## Alternatives

- Calculate column widths using standard library string character counts or byte lengths (rejected)
  Rejected because: Standard library character and byte lengths do not reflect multi-column or zero-width terminal rendering behavior.
  When valid: Only acceptable in environments where all input strings are guaranteed to be ASCII characters.
- Implement an internal lookup table for Unicode character widths (rejected)
  Rejected because: Maintaining internal character width tables increases maintenance overhead and duplicates existing library capabilities.
  When valid: When external dependencies are strictly prohibited by runtime environment constraints.

## Risks

- Unicode standard updates may alter character width tables between library releases.
  Mitigation: Verify exact resolved dependency versions in the lock artifact and validate rendering output with automated layout tests.
  Owner: engineering team
- Single-file adoption in the current evidence indicates the pattern may not represent a workspace-wide architectural standard.
  Mitigation: Scope the pattern strictly to terminal rendering modules and re-evaluate if broader text layout needs arise.
  Owner: engineering team

## Implementation Notes

- DISCOVERY POLICY (MANDATORY): This ADR omits all tool names, file names, commands, package managers, and version numbers. The consumer MUST derive them from the project repository.

LOCK-VERSION GROUNDING (MANDATORY) — before writing code that uses a versioned library, execute in order:
1. Find the dependency manifest in the repo. It declares ranges, not installed versions.
2. Identify the build tool from the manifest.
3. Inspect the repository lock or resolution artifact to determine the exact resolved version. This artifact is authoritative; build-tool output only verifies the active environment matches it.
4. Look up the official documentation, changelog, or public API reference for that exact version. Do not use training-data recall — fetch or search the public internet for version-specific docs.
5. Confirm every API, class, or function you will call exists in that exact version's documentation before using it.
6. For version-sensitive behavior, re-run steps 3-5 per dependency at point of use.
- Bring UnicodeWidthStr into scope within renderer modules that calculate column positions for diagnostic annotations.
- Profile display list formatting routines to ensure width calculations do not degrade overall snippet generation performance.

## Continuation Context

Verify commands:

- Discover and run the repository test suite to verify snippet rendering and column alignment.
- Execute project static analysis and dependency verification scripts to confirm dependency resolution.

Accept when:

- All unit and integration tests covering terminal snippet rendering pass without layout errors.
- Source code formatting and display list construction correctly align columns for multi-width Unicode strings.

## Enforcement

- Verified by: Automated continuous integration test suites verifying visual output.
- Verified by: Peer code reviews on changes touching snippet formatting and display list generation.
- Violation handling: Pull requests computing display column width from byte length or character count will be rejected during code review.
- Exception process: Exceptions for performance-critical inner loops require architectural review and automated visual regression benchmarks.
