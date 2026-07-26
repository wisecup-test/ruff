# Standardize Core Library Imports for Domain Model Construction: Domain Models Requiring

These rules are ALWAYS ACTIVE for all domain model files in the mdtest crate (lib.rs, diagnostic.rs, parser.rs, matcher.rs) that construct types for diagnostics, parsing, and test execution.

### Rules

- **R-55-001** MUST: Domain models requiring formatted output MUST import `std::fmt::{Display, Write}` and `colored::Colorize` for consistent presentation.
- **R-55-002** MUST: All file path parameters in public APIs MUST use `camino::Utf8Path` to enforce UTF-8 validity at compile time.
- **R-55-003** MUST: Diagnostic-related modules MUST import `ruff_db::diagnostic::Diagnostic` and `ruff_text_size::TextRange` for source code position handling.

### Verify

```bash
# Check camino::Utf8Path usage across domain model files
grep -r 'use camino::Utf8Path' crates/mdtest/src/ | wc -l

# Check ruff_text_size::TextRange usage
grep -r 'use ruff_text_size::TextRange' crates/mdtest/src/ | wc -l

# Verify no unused import warnings in build output
cargo build --package mdtest 2>&1 | grep -c 'unused import' || echo 0

# Run clippy to detect unused imports and non-idiomatic patterns
cargo clippy --package mdtest -- -D warnings
```

**Accept when:**
- All domain model files (lib.rs, diagnostic.rs, parser.rs, matcher.rs) import `camino::Utf8Path` for file path handling
- Diagnostic-related modules import `ruff_db::diagnostic::Diagnostic` and `ruff_text_size::TextRange`
- No unused import warnings appear in `cargo build` output for the mdtest package
- Clippy produces no warnings related to unused imports or non-idiomatic patterns

<enforcement>
Claude Code MUST NOT skip or defer verification. Pull requests introducing domain models without required imports are blocked until corrected. Violations of MUST rules require architectural review and documentation before exception approval.
</enforcement>