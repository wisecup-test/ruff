# Standardize Core Library Imports for Domain Model Construction: Domain Models Derive

These rules are ALWAYS ACTIVE for all domain model files in the mdtest crate (lib.rs, diagnostic.rs, parser.rs, matcher.rs) that construct types for diagnostics, parsing, and test execution.

### Rules

- **R-55-001** MUST: Domain models MUST import `camino::Utf8Path` for all file path parameters in public APIs to enforce UTF-8 validity at compile time.
- **R-55-002** MUST: Diagnostic-related modules MUST import `ruff_db::diagnostic::Diagnostic` and `ruff_text_size::TextRange` for source code position handling.
- **R-55-003** MUST: All domain model structs MUST derive `Clone` and `Debug` traits; add `serde::Deserialize` only when configuration parsing or serialization is required.
- **R-55-004** SHOULD: Domain models SHOULD use `ruff_text_size::TextRange` for source code positions and `std::ops::Range` for generic indexing operations.
- **R-55-005** SHOULD: New domain models SHOULD start by copying the import block from diagnostic.rs as a template, then remove unused imports.

### Verify

```bash
# Count camino::Utf8Path imports across domain model files
grep -r 'use camino::Utf8Path' crates/mdtest/src/ | wc -l

# Count ruff_text_size::TextRange imports
grep -r 'use ruff_text_size::TextRange' crates/mdtest/src/ | wc -l

# Check for unused import warnings
cargo build --package mdtest 2>&1 | grep -c 'unused import' || echo 0

# Verify diagnostic modules import required types
grep -l 'ruff_db::diagnostic::Diagnostic' crates/mdtest/src/diagnostic.rs
```

**Accept when:**
- All domain model files (lib.rs, diagnostic.rs, parser.rs, matcher.rs) import `camino::Utf8Path` for file path handling
- Diagnostic-related modules import both `ruff_db::diagnostic::Diagnostic` and `ruff_text_size::TextRange`
- No unused import warnings appear in `cargo build` output for the mdtest package
- All domain model structs derive at minimum `Clone` and `Debug`

<enforcement>
Claude Code MUST NOT skip or defer verification. All R-55-### rules are mandatory for domain model construction in mdtest. Violations of MUST rules block merge; SHOULD rules trigger review comments but do not block if justified.
</enforcement>