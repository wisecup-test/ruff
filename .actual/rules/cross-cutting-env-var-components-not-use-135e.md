---
version: 2
name: cross-cutting-env-var-components-not-use-135e
description: "Environment Variable Access via std::env::var: Components Not Use Std Env Var"
metadata:
  actual:
    adr_id: 135e9004-d2b3-4da3-a059-ef8041ae6da7
    status: accepted
    candidate_group_id: 41b3bd78-f75a-4155-ae16-bcf4660f8975
    evidence:
      source: deep
  scope:
    root: crates/ty_vendored
---

# Environment Variable Access via std::env::var: Components Not Use Std Env Var

Scope: applies to `crates/ty_vendored/**`.

These rules are ALWAYS ACTIVE for:
- Build script execution environments requiring directory path resolution
- Environment variable access using std::env::var

### Rules

- **R-135E9004-001** MUST_NOT: Components MUST NOT use std::env::var for handling sensitive credentials or secrets without an explicit secrets management abstraction.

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
