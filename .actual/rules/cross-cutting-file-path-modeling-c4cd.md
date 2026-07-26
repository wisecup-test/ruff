# Standardize Core Library Imports for Domain Model Construction: File Path Modeling

These rules are ALWAYS ACTIVE for all domain model files in the mdtest crate (lib.rs, diagnostic.rs, parser.rs, matcher.rs) that construct types for diagnostics, parsing, and test execution.

### Rules

- **R-55-001** MUST: File path modeling MUST use camino::Utf8Path rather than std::path::Path to enforce UTF-8 validity at the type level.
- **R-55-002** MUST: Diagnostic-related modules MUST import ruff_db::diagnostic::Diagnostic and ruff_text_size::TextRange for source code position handling.
- **R-55-003** MUST: All domain model structs MUST apply #[derive(Clone, Debug)]; add serde::Deserialize only when configuration parsing or serialization is required.

### Verify

```bash
# Verify camino::Utf8Path usage in domain models
grep -r 'use camino::Utf8Path' crates/mdtest/src/ | wc -l

# Verify ruff_text_size::TextRange usage in diagnostic modules
grep -r 'use ruff_text_size::TextRange' crates/mdtest/src/ | wc -l

# Check for unused import warnings
cargo build --package mdtest 2>&1 | grep -c 'unused import' || echo 0
```

**Accept when:**
- All domain model files (lib.rs, diagnostic.rs, parser.rs, matcher.rs) import camino::Utf8Path for file path handling
- Diagnostic-related modules import ruff_db::diagnostic::Diagnostic and ruff_text_size::TextRange
- No unused import warnings appear in cargo build output for the mdtest package
- All domain model structs include #[derive(Clone, Debug)] annotations

<enforcement>
Clause Code MUST NOT skip or defer verification. Pull requests introducing domain models without required imports are blocked until corrected. Clippy warnings for unused imports must be resolved before merge. Violations of MUST rules require architectural review and documentation in module-level comments.
</enforcement>