# Standardize Core Library Imports for Domain Model Construction: Matcher Domain Models

These rules are ALWAYS ACTIVE for all domain model files in the mdtest crate (lib.rs, diagnostic.rs, parser.rs, matcher.rs) that construct types for diagnostics, parsing, and test execution.

### Rules

- **R-55-001** MUST: Matcher domain models MUST import camino::Utf8Path for all file path parameters in public APIs to enforce UTF-8 validity at compile time.
- **R-55-002** MUST: Diagnostic-related modules MUST import ruff_db::diagnostic::Diagnostic and ruff_text_size::TextRange for source code position handling.
- **R-55-003** MUST: All domain model structs MUST derive Clone and Debug; add serde::Deserialize only when configuration parsing or serialization is required.
- **R-55-004** SHOULD: Use ruff_text_size::TextRange for source code positions and std::ops::Range for generic indexing operations; the former integrates with ruff_db diagnostics.
- **R-55-005** MAY: Matcher domain models MAY use std::sync::LazyLock for cached regex patterns or other expensive initialization.

### Verify

```bash
# Count camino::Utf8Path imports across domain model files
grep -r 'use camino::Utf8Path' crates/mdtest/src/ | wc -l

# Count ruff_text_size::TextRange imports in diagnostic modules
grep -r 'use ruff_text_size::TextRange' crates/mdtest/src/ | wc -l

# Check for unused import warnings
cargo build --package mdtest 2>&1 | grep -c 'unused import' || echo 0

# Verify no clippy warnings for non-idiomatic patterns
cargo clippy --package mdtest 2>&1 | grep -c 'warning' || echo 0
```

**Accept when:**
- All domain model files (lib.rs, diagnostic.rs, parser.rs, matcher.rs) import camino::Utf8Path for file path handling
- Diagnostic-related modules import ruff_db::diagnostic::Diagnostic and ruff_text_size::TextRange
- No unused import warnings appear in cargo build output for the mdtest package
- All domain model structs derive Clone and Debug as required
- No clippy warnings for non-idiomatic import patterns

<enforcement>
Claude Code MUST NOT skip or defer verification. All MUST rules (R-55-001, R-55-002, R-55-003) are mandatory and must be verified before accepting code. SHOULD rules (R-55-004) should be followed unless justified in code review. MAY rules (R-55-005) are optional but encouraged. Violations of MUST rules block merge; violations of SHOULD rules trigger review comments; violations of MAY rules require only inline justification.
</enforcement>