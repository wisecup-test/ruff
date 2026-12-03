---
version: 2
name: cross-cutting-language-server-query-modules-obtain-cb23
description: "Adoption of ruff_db Incremental Parsing and File Abstractions Across IDE Query Services: Language Server Query Modules Obtain Abstract"
metadata:
  actual:
    adr_id: cb234e82-647f-4c86-b57d-0ab82e0257b7
    status: accepted
    candidate_group_id: 996e7d48-0511-4070-b972-a0a0ee5f554f
    evidence:
      source: deep
  scope:
    root: crates/ty_ide
    paths:
      - src/**
---

# Adoption of ruff_db Incremental Parsing and File Abstractions Across IDE Query Services: Language Server Query Modules Obtain Abstract

Scope: applies to `crates/ty_ide/src/**`.

These rules are ALWAYS ACTIVE for:
- All language server protocol query providers and IDE feature implementations within the editor support layer.
- All unit and snapshot test fixtures verifying IDE navigation, analysis, and code presentation features.

### Rules

- **R-CB234E82-001** MUST: Language server query modules MUST obtain abstract syntax trees and file metadata through the adopted compiler database abstractions parsed_module and File.

### Verify

- manifest_path=$(find . -maxdepth 2 -name "*manifest*" -o -name "*project*" -o -name "*[Cc]argo.toml*" | head -n 1) && [ -n "$manifest_path" ] && echo "Manifest discovered"
- find . -type f -exec grep -l "parsed_module" {} + | head -n 5 && echo "Database query pattern verified"

**Accept when:**

- All IDE analysis modules obtain parsed syntax trees exclusively via compiler database queries without independent re-parsing.
- Automated workspace test suites verify query determinism and snapshot parity across all language server providers.
- Compilation and static analysis checks pass with zero unresolved database dependency references.

<enforcement>
Claude Code MUST NOT skip or defer verification.
- Verified by: Automated continuous integration test execution ensuring all language feature queries compile against database bounds.
- Verified by: Code review verifications preventing direct lexing or unmemoized AST construction in language service modules.
- Violation handling: Pull requests introducing ad-hoc AST parsers or bypassing database abstractions are rejected during automated review.
- Violation handling: Violations flagged during development must be refactored to consume the standard database query abstractions.
- Exception process: Submit architectural review requests detailing performance or design blockers preventing the use of compiler database query interfaces.
- Exception process: Document the technical necessity and isolation plan for any localized parsing exceptions in the query module documentation.
</enforcement>
