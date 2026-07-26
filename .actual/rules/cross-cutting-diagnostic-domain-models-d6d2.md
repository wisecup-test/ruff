# Standardize Core Library Imports for Domain Model Construction: Diagnostic Domain Models

These rules are ALWAYS ACTIVE for all domain model files in the mdtest crate (lib.rs, diagnostic.rs, parser.rs, matcher.rs) that construct diagnostic, parsing, and test execution domain models.

### Rules

- **R-55-001** MUST: Diagnostic domain models MUST import `ruff_db::diagnostic::Diagnostic`, `ruff_source_file::OneIndexed`, and `ruff_text_size::TextRange` for position tracking.
- **R-55-002** MUST: All domain model files MUST import `camino::Utf8Path` for file path handling to enforce UTF-8 validity at compile time.
- **R-55-003** MUST: Diagnostic-related modules MUST import `ruff_db::diagnostic::Diagnostic` and `ruff_text_size::TextRange` for diagnostic construction and source position tracking.
- **R-55-004** SHOULD: Use `ruff_text_size::TextRange` for source code positions and `std::ops::Range` for generic indexing operations; the former integrates with ruff_db diagnostics.
- **R-55-005** SHOULD: Apply `#[derive(Clone, Debug)]` to all domain model structs; add `serde::Deserialize` only when configuration parsing or serialization is required.
- **R-55-006** MAY: Convert `camino::Utf8Path` to `std::path::Path` only at OS boundaries.

### Verify

```bash
# Count camino::Utf8Path imports across domain model files
grep -r 'use camino::Utf8Path' crates/mdtest/src/ | wc -l

# Count ruff_text_size::TextRange imports
grep -r 'use ruff_text_size::TextRange' crates/mdtest/src/ | wc -l

# Check for unused import warnings
cargo build --package mdtest 2>&1 | grep -c 'unused import' || echo 0

# Verify diagnostic imports in diagnostic.rs
grep -E 'use ruff_db::diagnostic::Diagnostic|use ruff_source_file::OneIndexed|use ruff_text_size::TextRange' crates/mdtest/src/diagnostic.rs
```

**Accept when:**
- All domain model files (lib.rs, diagnostic.rs, parser.rs, matcher.rs) import `camino::Utf8Path` for file path handling
- Diagnostic-related modules import `ruff_db::diagnostic::Diagnostic` and `ruff_text_size::TextRange`
- No unused import warnings appear in `cargo build` output for the mdtest package
- All domain model structs have `#[derive(Clone, Debug)]` applied

<enforcement>
Claude Code MUST NOT skip or defer verification. Code review checklist MUST verify import consistency in new domain model modules. CI pipeline MUST run `cargo clippy` to detect unused imports. Automated grep-based checks in CI MUST verify presence of required imports in diagnostic and parser modules. Pull requests introducing domain models without required imports are blocked until corrected.
</enforcement>