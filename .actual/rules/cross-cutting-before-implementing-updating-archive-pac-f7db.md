---
version: 2
name: cross-cutting-before-implementing-updating-archive-pac-f7db
description: "Adoption of zip for Build-Time Archive Compression: Before Implementing Updating Archive Packaging Routines"
metadata:
  actual:
    adr_id: f7dbe745-6b73-40c0-a890-464ac2e7361c
    status: accepted
    candidate_group_id: ff079ec3-8d71-4f1a-a2e8-40d818eb5a52
    evidence:
      source: deep
  scope:
    root: crates/ty_vendored
---

# Adoption of zip for Build-Time Archive Compression: Before Implementing Updating Archive Packaging Routines

Scope: applies to `crates/ty_vendored/**`.

These rules are ALWAYS ACTIVE for:
- Build-time asset packaging and archive creation for vendored components.

### Rules

- **R-F7DBE745-001** MUST: Before implementing or updating archive packaging routines, the consumer MUST inspect the repository dependency resolution lock artifact to identify and verify the exact resolved version of the zip library.

### Verify

- Discover the project build execution script from the repository manifest and run the build-time asset packaging step.
- Discover and execute the automated test suite associated with vendored asset extraction and archive validation.

**Accept when:**

- Archive files are successfully generated in the environment output directory using the configured compression method.
- Automated verification routines confirm archive structural integrity across target platforms.

<enforcement>
Claude Code MUST NOT skip or defer verification.
- Verified by: Automated continuous integration checks executing build scripts and test suites.
- Verified by: Peer code reviews auditing changes to build-time packaging logic.
- Violation handling: Continuous integration builds fail if archive packaging outputs outside designated build output directories or encounters unhandled compression errors.
- Violation handling: Code review rejection for any build script introducing alternate unvetted archive libraries.
- Exception process: Submit an architectural review request with justification if an alternative packaging format is strictly required by target runtimes.
</enforcement>
