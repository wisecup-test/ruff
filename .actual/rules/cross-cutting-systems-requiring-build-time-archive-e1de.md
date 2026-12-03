---
version: 2
name: cross-cutting-systems-requiring-build-time-archive-e1de
description: "Adoption of zip for Build-Time Archive Compression: Systems Requiring Build Time Archive Packaging"
metadata:
  actual:
    adr_id: e1de63ce-f75e-4a30-a72e-c75d2937a9ce
    status: accepted
    candidate_group_id: ff079ec3-8d71-4f1a-a2e8-40d818eb5a52
    evidence:
      source: deep
  scope:
    root: crates/ty_vendored
---

# Adoption of zip for Build-Time Archive Compression: Systems Requiring Build Time Archive Packaging

Scope: applies to `crates/ty_vendored/**`.

These rules are ALWAYS ACTIVE for:
- Build-time asset packaging and archive creation for vendored components.

### Rules

- **R-E1DE63CE-001** MUST: Systems requiring build-time archive packaging MUST use the zip library and configure compression using zip::CompressionMethod.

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
