---
version: 2
name: cross-cutting-build-time-packaging-scripts-not-d17c
description: "Adoption of zip for Build-Time Archive Compression: Build Time Packaging Scripts Not Bypass"
metadata:
  actual:
    adr_id: d17c3a0f-2bfc-4d92-8549-5521fdd8234a
    status: accepted
    candidate_group_id: ff079ec3-8d71-4f1a-a2e8-40d818eb5a52
    evidence:
      source: deep
  scope:
    root: crates/ty_vendored
---

# Adoption of zip for Build-Time Archive Compression: Build Time Packaging Scripts Not Bypass

Scope: applies to `crates/ty_vendored/**`.

These rules are ALWAYS ACTIVE for:
- Build-time asset packaging and archive creation for vendored components.

### Rules

- **R-D17C3A0F-001** MUST_NOT: Build-time packaging scripts MUST NOT bypass error handling during archive entry creation or stream writing.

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
