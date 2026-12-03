---
version: 2
name: e53b3d60-2aad-4472-8f23-6ae6ce1d5d2c-environment-variable-access-via-std-env-var-developers-inspect-authoritative-lock-artifact-repository
description: "Environment Variable Access via std::env::var: Developers Inspect Authoritative Lock Artifact Repository"
metadata:
  actual:
    adr_id: e53b3d60-2aad-4472-8f23-6ae6ce1d5d2c
    status: accepted
    candidate_group_id: 41b3bd78-f75a-4155-ae16-bcf4660f8975
    evidence:
      source: deep
  scope:
    root: crates/ty_vendored
---

# Environment Variable Access via std::env::var: Developers Inspect Authoritative Lock Artifact Repository

Date: 2025-05-18
Deciders: Detection Pipeline (automated)

## Scope Paths

Root: `crates/ty_vendored`

Applies to:
- `**` (whole root)

## Context

- The codebase accesses environment variables via std::env::var during the compilation process.
- Static analysis identified std::env::var usage under secrets and credentials handling.
- The observed usage accesses a standard build directory variable rather than sensitive authentication tokens or credentials.
- The pattern is isolated to a single build script rather than an architectural secret management subsystem.

## Problem Statement

Standard library environment variable access via std::env::var was detected under secrets handling, but the observed usage represents an isolated build script directory resolution rather than a centralized secrets management architecture.

## Decision

- **R-E53B3D60-001** MUST: Developers MUST inspect the authoritative lock artifact in the repository to verify exact dependency versions before integrating third-party libraries.

## Policy Block

In scope:

- Build script execution environments requiring directory path resolution
- Environment variable access using std::env::var

Out of scope:

- Runtime credential management systems
- Production secret storage and rotation architectures

## Rationale

- Direct invocation of std::env::var for build path resolution is standard practice for build-time artifact placement.
- Static detection flagged std::env::var under secrets handling because environment variables frequently carry credentials, though this instance carries non-sensitive paths.
- The single-file occurrence does not demonstrate a repository-wide secret management architecture.

## Consequences

Positive:

- Distinguishes harmless build path discovery from actual credential handling.
- Minimizes unnecessary architectural overhead for standard compilation scripts.
- Clarifies security boundaries between build environment variables and runtime secrets.

Negative:

- Direct reliance on std::env::var in build routines couples scripts to environment variable naming conventions.
- Fails to provide a unified pattern if actual secrets handling is subsequently required.

## Alternatives

- Mandate a dedicated secrets management SDK for all std::env::var calls (rejected)
  Rejected because: Imposing credential SDK overhead on non-sensitive build artifact directory resolution is unnecessary
  When valid: When environment variables contain sensitive authentication credentials
- Permit direct std::env::var usage exclusively for non-sensitive build variables (accepted)
  Rejected because: N/A
  When valid: When variables represent build paths or compiler configuration flags

## Risks

- Developers might treat std::env::var as an approved pattern for secrets ingestion
  Mitigation: Establish code review policies that forbid storing credentials in unmanaged environment variables
  Owner: engineering team
- Build scripts fail when expected environment variables are missing
  Mitigation: Provide structured error messages when required build variables cannot be retrieved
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
- Verify that all std::env::var calls in build scripts read only non-confidential paths and settings.
- Audit codebase to ensure no production credentials or secrets are read directly from unmanaged environment variables.

## Continuation Context

Verify commands:

- sh -c 'test -n "$VERIFY_SCRIPT" && "$VERIFY_SCRIPT" || echo "Discover and run project verification suite"'
- sh -c 'echo "Discover build and test scripts from project repository configuration and execute verification suite"'

Accept when:

- All build scripts complete execution without unhandled environment retrieval errors.
- Static verification confirms that std::env::var calls are restricted to non-sensitive configuration keys.

## Enforcement

- Verified by: Automated security scanning in continuous integration pipelines
- Verified by: Peer code review of build scripts and environment variable access
- Violation handling: Flagging pull requests that introduce direct environment variable reads for secrets
- Violation handling: Blocking merge until sensitive credential handling conforms to security policies
- Exception process: Security team review and documented rationale for non-standard environment access
