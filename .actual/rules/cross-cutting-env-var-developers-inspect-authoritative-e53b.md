---
version: 2
name: cross-cutting-env-var-developers-inspect-authoritative-e53b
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

Scope: applies to `crates/ty_vendored/**`.

These rules are ALWAYS ACTIVE for:
- Build script execution environments requiring directory path resolution
- Environment variable access using std::env::var

### Rules

- **R-E53B3D60-001** MUST: Developers MUST inspect the authoritative lock artifact in the repository to verify exact dependency versions before integrating third-party libraries.

### Verify

- sh -c 'test -n "$VERIFY_SCRIPT" && "$VERIFY_SCRIPT" || echo "Discover and run project verification suite"'
- sh -c 'echo "Discover build and test scripts from project repository configuration and execute verification suite"'

**Accept when:**

- All build scripts complete execution without unhandled environment retrieval errors.
- Static verification confirms that std::env::var calls are restricted to non-sensitive configuration keys.

<enforcement>
Claude Code MUST NOT skip or defer verification.
- Verified by: Automated security scanning in continuous integration pipelines
- Verified by: Peer code review of build scripts and environment variable access
- Violation handling: Flagging pull requests that introduce direct environment variable reads for secrets
- Violation handling: Blocking merge until sensitive credential handling conforms to security policies
- Exception process: Security team review and documented rationale for non-standard environment access
</enforcement>
