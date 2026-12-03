---
version: 2
name: cross-cutting-snapshot-changes-explicitly-reviewed-com-5dd2
description: "Insta Snapshot Testing for Formatter Output and Comment Structure Verification: Snapshot Changes Explicitly Reviewed Committed Alongside"
metadata:
  actual:
    adr_id: 5dd2e5ab-b5ef-4d85-a91a-dd8a33140af0
    status: accepted
    candidate_group_id: 4e1999c6-b3c2-4a21-aa9b-9c1ad8029ee7
    evidence:
      source: deep
  scope:
    root: crates/ruff_python_formatter
    paths:
      - src/**
---

# Insta Snapshot Testing for Formatter Output and Comment Structure Verification: Snapshot Changes Explicitly Reviewed Committed Alongside

Scope: applies to `crates/ruff_python_formatter/src/**`.

These rules are ALWAYS ACTIVE for:
- Unit and integration test suites validating code formatting output, AST printing, or comment attachment structures.

### Rules

- **R-5DD2E5AB-001** MUST: Snapshot changes MUST be explicitly reviewed and committed alongside the code modifications that triggered the layout or structural difference.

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
