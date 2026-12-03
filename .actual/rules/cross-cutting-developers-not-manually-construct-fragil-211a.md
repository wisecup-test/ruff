---
version: 2
name: cross-cutting-developers-not-manually-construct-fragil-211a
description: "Insta Snapshot Testing for Formatter Output and Comment Structure Verification: Developers Not Manually Construct Fragile Inline"
metadata:
  actual:
    adr_id: 211a3b65-880f-4423-b3c1-86cb0f7ecfb5
    status: accepted
    candidate_group_id: 4e1999c6-b3c2-4a21-aa9b-9c1ad8029ee7
    evidence:
      source: deep
  scope:
    root: crates/ruff_python_formatter
    paths:
      - src/**
---

# Insta Snapshot Testing for Formatter Output and Comment Structure Verification: Developers Not Manually Construct Fragile Inline

Scope: applies to `crates/ruff_python_formatter/src/**`.

These rules are ALWAYS ACTIVE for:
- Unit and integration test suites validating code formatting output, AST printing, or comment attachment structures.

### Rules

- **R-211A3B65-001** MUST_NOT: Developers MUST NOT manually construct fragile inline string comparisons for verbose multi-line formatted code or comment maps when snapshot verification macros are available.

### Verify

- Execute the repository test runner targeting the formatter test suite to verify snapshot assertions against recorded references.
- Run the repository verification directive to detect any uncommitted or mismatched snapshot files.

**Accept when:**

- All snapshot assertions execute cleanly against recorded snapshot references during test suite execution
- New formatting and comment handling test cases record verifiable snapshot baselines without manual assertion formatting errors
- Continuous integration verification completes without uncommitted snapshot drift or assertion failures

<enforcement>
Claude Code MUST NOT skip or defer verification.
- Verified by: Automated continuous integration test suites verifying that all snapshot assertions match baseline records
- Verified by: Code review verification ensuring that modified snapshots correspond to intended formatting behavior changes
- Violation handling: Automated builds fail immediately if snapshot tests detect unmatched output or pending snapshot updates
- Violation handling: Pull requests introducing unreviewed or unintended snapshot diffs are blocked from merging
- Exception process: Developers seeking an exemption from snapshot testing for specific complex fixtures must submit an architectural justification to the engineering team.
</enforcement>
