# Standardize Public Protocol Definitions Using Rust Trait Derivation with External Type Imports: Domain Model Types

These rules are ALWAYS ACTIVE for all domain model types in the mdtest crate (diagnostic.rs, assertion.rs) and public API types that expose diagnostic, range, or position information.

### Rules

- **R-PROTO-001** MUST: Domain model types MUST import standardized types from established external crates (ruff_db, ruff_source_file, ruff_text_size) rather than defining custom equivalents.
- **R-PROTO-002** MUST: Use #[derive(Debug, Clone, PartialEq)] as a baseline for domain types; add additional derives (Serialize, Deserialize) as needed for protocol requirements.
- **R-PROTO-003** MUST: For range tracking, always use TextRange and access via .start() and .end() methods.
- **R-PROTO-004** SHOULD: When composing std::ops traits with domain types, implement Deref to enable ergonomic access patterns while maintaining type safety.
- **R-PROTO-005** SHOULD: When creating new domain models, start by importing required types from ruff_db, ruff_source_file, and ruff_text_size before defining struct fields.

### Verify

```bash
# Verify consistent ruff_db::diagnostic::Diagnostic imports
grep -r 'use ruff_db::diagnostic::Diagnostic' crates/mdtest/src/ | wc -l

# Verify consistent ruff_text_size::TextRange imports
grep -r 'use ruff_text_size::TextRange' crates/mdtest/src/ | wc -l

# Verify no compilation errors in mdtest package
cargo check --package mdtest 2>&1 | grep -c 'error' || echo '0'
```

**Accept when:**
- All domain model files in crates/mdtest/src/ import standardized types from ruff ecosystem crates
- Grep commands show consistent usage of TextRange and Diagnostic types across diagnostic.rs and assertion.rs
- Cargo check passes with zero compilation errors for the mdtest package
- No custom equivalents of TextRange or Diagnostic are defined in domain model files

<enforcement>
Claude Code MUST NOT skip or defer verification. All domain model types must be audited for compliance with R-PROTO-001 through R-PROTO-005 before accepting changes to diagnostic.rs, assertion.rs, or related public API types.
</enforcement>