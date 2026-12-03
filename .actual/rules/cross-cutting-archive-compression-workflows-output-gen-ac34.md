---
version: 2
name: cross-cutting-archive-compression-workflows-output-gen-ac34
description: "Adoption of zip for Build-Time Archive Compression: Archive Compression Workflows Output Generated Artifacts"
metadata:
  actual:
    adr_id: ac34c209-6b8f-4594-abbd-725d3f691f03
    status: accepted
    candidate_group_id: ff079ec3-8d71-4f1a-a2e8-40d818eb5a52
    evidence:
      source: deep
  scope:
    root: crates/ty_vendored
---

# Adoption of zip for Build-Time Archive Compression: Archive Compression Workflows Output Generated Artifacts

Scope: applies to `crates/ty_vendored/**`.

These rules are ALWAYS ACTIVE for:
- Build-time asset packaging and archive creation for vendored components.

### Rules

- **R-AC34C209-001** MUST: Archive compression workflows MUST output generated artifacts strictly into the environment-provided build output directory and MUST NOT write unmanaged files to source control paths.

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
