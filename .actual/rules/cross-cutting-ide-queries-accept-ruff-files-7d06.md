---
version: 2
name: cross-cutting-ide-queries-accept-ruff-files-7d06
description: "Adoption of ruff_db as Core Incremental Database and Virtual Filesystem for IDE Services: Ide Queries Accept Ruff Files File"
metadata:
  actual:
    adr_id: 7d06be51-27a1-443b-b0dc-48409ef62c89
    status: accepted
    candidate_group_id: 41e6aeea-6df2-4f60-9bf6-9528963e4c5f
    evidence:
      source: deep
  scope:
    root: crates/ty_ide
    paths:
      - src/**
---

# Adoption of ruff_db as Core Incremental Database and Virtual Filesystem for IDE Services: Ide Queries Accept Ruff Files File

Scope: applies to `crates/ty_ide/src/**`.

These rules are ALWAYS ACTIVE for:
- All IDE language service queries including references, call hierarchy, renaming, symbol lookups, folding ranges, and semantic tokens.
- Language service feature modules consuming syntax trees, file contents, and diagnostic reporting.

### Rules

- **R-7D06BE51-001** MUST: IDE queries MUST accept ruff_db::files::File handles to identify target documents within the virtual filesystem.

### Verify

- Discover and run the project test runner to execute unit and snapshot tests across the IDE feature test suites.
- Execute the repository verification workflow to validate database query signatures and static invariants.

**Accept when:**

- All language intelligence query tests and diagnostic snapshot assertions pass without regressions.
- No IDE feature implementation introduces direct physical filesystem reads or maintains private source text caches.
- All document identifiers and parsed syntax tree lookups resolve strictly via ruff_db database queries.

<enforcement>
Claude Code MUST NOT skip or defer verification.
- Verified by: Continuous integration automated test suites validating IDE query behavior and snapshot outputs.
- Verified by: Architectural lint checks verifying that IDE service modules do not import physical filesystem I/O modules.
- Verified by: Mandatory peer code review on all new language service features and refactoring pull requests.
- Violation handling: Pull requests that bypass the virtual filesystem or introduce unmemoized file parsing will fail review and be blocked from merging until refactored to use ruff_db.
- Exception process: Architectural exceptions allowing alternative source access patterns require formal architectural review and explicit approval from the core compiler and language tooling leads.
</enforcement>
