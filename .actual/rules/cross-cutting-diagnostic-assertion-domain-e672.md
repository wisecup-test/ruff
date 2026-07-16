# Standardize Public Protocol Definitions Using Rust Trait Derivation with External Type Imports: Diagnostic Assertion Domain

These rules are ALWAYS ACTIVE for all domain model types in the mdtest crate (diagnostic.rs, assertion.rs) and public API types that expose diagnostic, range, or position information.

### Rules

- **R-DIAG-001** SHOULD: Diagnostic and assertion domain types SHOULD import `ruff_db::diagnostic::Diagnostic` as the base protocol for error reporting.
- **R-DIAG-002** SHOULD: Use `#[derive(Debug, Clone, PartialEq)]` as a baseline for domain types; add additional derives (Serialize, Deserialize) as needed for protocol requirements.
- **R-DIAG-003** SHOULD: For range tracking, always use `TextRange` from `ruff_text_size` and access via `.start()` and `.end()` methods.
- **R-DIAG-004** SHOULD: Import required types from `ruff_db`, `ruff_source_file`, and `ruff_text_size` before defining struct fields in new domain models.
- **R-DIAG-005** SHOULD: When composing `std::ops` traits with domain types, implement `Deref` to enable ergonomic access patterns while maintaining type safety.

### Verify

```bash
# Verify ruff_db::diagnostic::Diagnostic imports
grep -r 'use ruff_db::diagnostic::Diagnostic' crates/mdtest/src/ | wc -l

# Verify ruff_text_size::TextRange imports
grep -r 'use ruff_text_size::TextRange' crates/mdtest/src/ | wc -l

# Verify no compilation errors
cargo check --package mdtest 2>&1 | grep -c 'error' || echo '0'
```

**Accept when:**
- All domain model files in `crates/mdtest/src/` import standardized types from ruff ecosystem crates
- Grep commands show consistent usage of `TextRange` and `Diagnostic` types across diagnostic.rs and assertion.rs
- Cargo check passes with zero compilation errors for the mdtest package

<enforcement>
Claude Code MUST NOT skip or defer verification. All domain types must demonstrate compliance with ruff ecosystem type imports before acceptance.
</enforcement>