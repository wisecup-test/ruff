# Standardize Public Protocol Definitions Using Rust Trait Derivation with External Type Imports: Domain Models Compose

These rules are ALWAYS ACTIVE for all domain model types in the mdtest crate (diagnostic.rs, assertion.rs) and public API types that expose diagnostic, range, or position information.

### Rules

- **R-PROTO-001** SHOULD: Domain models SHOULD compose std::ops traits (Deref, Range) with domain-specific types to enable idiomatic Rust usage patterns.
- **R-PROTO-002** MUST: All domain model files in crates/mdtest/src/ MUST import standardized types from ruff ecosystem crates (ruff_db, ruff_source_file, ruff_text_size, ruff_python_ast, ruff_python_trivia).
- **R-PROTO-003** MUST: Range tracking MUST always use TextRange and access via .start() and .end() methods as shown in diagnostic_range.start(), ranged_assertion.start() patterns.
- **R-PROTO-004** SHOULD: New domain models SHOULD use #[derive(Debug, Clone, PartialEq)] as a baseline; add additional derives (Serialize, Deserialize) as needed for protocol requirements.
- **R-PROTO-005** MUST: Domain types implementing Deref MUST maintain type safety while enabling ergonomic access patterns.
- **R-PROTO-006** MUST: Custom equivalents of TextRange or Diagnostic MUST NOT be introduced without architectural review and documented technical justification.

### Verify

```bash
# Verify consistent ruff ecosystem type imports
grep -r 'use ruff_db::diagnostic::Diagnostic' crates/mdtest/src/ | wc -l
grep -r 'use ruff_text_size::TextRange' crates/mdtest/src/ | wc -l

# Verify no compilation errors
cargo check --package mdtest 2>&1 | grep -c 'error' || echo '0'

# Verify no custom range/diagnostic type definitions
grep -r 'struct.*Range' crates/mdtest/src/ | grep -v 'TextRange' | wc -l
grep -r 'struct.*Diagnostic' crates/mdtest/src/ | grep -v 'ruff_db' | wc -l
```

**Accept when:**
- All domain model files in crates/mdtest/src/ import standardized types from ruff ecosystem crates
- Grep commands show consistent usage of TextRange and Diagnostic types across diagnostic.rs and assertion.rs
- Cargo check passes with zero compilation errors for the mdtest package
- No custom equivalents of TextRange or Diagnostic are defined in domain model files
- All new domain types use standard derive macros (Debug, Clone, PartialEq at minimum)

<enforcement>
Claude Code MUST NOT skip or defer verification. CI pipeline MUST fail if domain types do not import required ruff ecosystem types. Pull requests introducing custom equivalents of TextRange or Diagnostic MUST be blocked pending architectural review.
</enforcement>