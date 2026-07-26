# Standardize Rust derive Macros for Domain Model Type Generation: Domain Model Types

These rules are ALWAYS ACTIVE for all domain model types in `crates/mdtest/src/*.rs` modules representing test suites, code blocks, diagnostics, parser state, and matcher results.

### Rules

- **R-DERIVE-001** MUST: Domain model types MUST derive `Debug` to enable tracing output via `tracing::error!` and diagnostic formatting.
- **R-DERIVE-002** MUST: All domain model types in `crates/mdtest/src/*.rs` that represent immutable test metadata MUST derive at least `Clone` and `Debug`.
- **R-DERIVE-003** MUST: Parser state types (DirectiveMap, ParserState) MUST derive `Default` for zero-cost initialization.
- **R-DERIVE-004** MUST: Configuration types loaded from markdown directives (MdtestDirective, TestConfiguration) MUST derive `serde::Deserialize`.
- **R-DERIVE-005** SHOULD: Document in rustdoc comments when manual trait implementations are preferred over derive macros (e.g., types with non-cloneable resources).
- **R-DERIVE-006** MAY: Use `cargo-expand` or rust-analyzer to inspect generated code and verify derived implementations match expectations.

### Verify

```bash
# Count derive macro usage across domain model files
grep -r '#\[derive(' crates/mdtest/src/*.rs | grep -E '(Clone|Debug|Default|Deserialize)' | wc -l

# Check for clippy warnings about missing trait methods
cargo clippy --package mdtest -- -D clippy::missing_trait_methods

# Run test suite and check for derive-related issues
cargo test --package mdtest --lib -- --nocapture 2>&1 | grep -i 'derive'

# Verify all domain types have required derives
grep -r 'pub struct\|pub enum' crates/mdtest/src/*.rs | while read line; do
  if ! echo "$line" | grep -q '#\[derive'; then
    echo "Missing derive: $line"
  fi
done
```

**Accept when:**
- All domain model types in `crates/mdtest/src/*.rs` derive at least `Clone` and `Debug`
- Parser state types derive `Default` and configuration types derive `serde::Deserialize`
- Clippy passes without warnings about missing trait implementations or inefficient clones
- Test suite execution completes without performance regressions in snapshot comparison or diagnostic filtering
- No domain types lack required derive macros as verified by grep audit

<enforcement>
Claude Code MUST NOT skip or defer verification. All domain model types must be audited for proper derive macro application before code review approval. Performance regression tests must pass for clone operations in hot paths.
</enforcement>