# Standardize Rust derive Macros for Domain Model Type Generation: Domain Model Types

These rules are ALWAYS ACTIVE for all domain model types in `crates/mdtest/src/*.rs` modules that represent test suites, code blocks, diagnostics, parser state, and matcher results.

### Rules

- **R-DERIVE-001** MUST: Domain model types in mdtest modules MUST derive `Clone` to support snapshot operations and diagnostic filtering workflows.
- **R-DERIVE-002** MUST: Parser state types (DirectiveMap, ParserState) MUST derive `Default` for zero-cost initialization.
- **R-DERIVE-003** MUST: Configuration types loaded from markdown directives MUST derive `serde::Deserialize`.
- **R-DERIVE-004** SHOULD: All domain model types representing immutable test metadata SHOULD derive `Debug` for diagnostic output and tracing operations.
- **R-DERIVE-005** MAY: Types with non-cloneable resources (file handles, database connections) MAY request exception EXC-001 to use manual trait implementations instead of derive macros.

### Verify

```bash
# Count derive macro usage across mdtest modules
grep -r '#\[derive(' crates/mdtest/src/*.rs | grep -E '(Clone|Debug|Default|Deserialize)' | wc -l

# Run clippy to detect missing trait implementations
cargo clippy --package mdtest -- -D clippy::missing_trait_methods

# Execute test suite and check for derive-related issues
cargo test --package mdtest --lib -- --nocapture 2>&1 | grep -i 'derive'

# Verify all domain types have Clone and Debug
grep -r 'pub struct\|pub enum' crates/mdtest/src/*.rs | while read line; do
  type_name=$(echo "$line" | sed -E 's/.*pub (struct|enum) ([^ {<]+).*/\2/')
  if ! grep -B5 "pub (struct|enum) $type_name" crates/mdtest/src/*.rs | grep -q '#\[derive.*Clone'; then
    echo "Missing Clone: $type_name"
  fi
done
```

**Accept when:**
- All domain model types in `crates/mdtest/src/*.rs` derive at least `Clone` and `Debug`
- Parser state types derive `Default` and configuration types derive `serde::Deserialize`
- Clippy passes without warnings about missing trait implementations or inefficient clones
- Test suite execution completes without performance regressions in snapshot comparison or diagnostic filtering
- No domain types lack required derive macros unless documented with exception EXC-001

<enforcement>
Claude Code MUST NOT skip or defer verification. All domain model types must be checked for appropriate derive macro presence before code review approval. Performance regression tests must be run to flag expensive clone operations in hot paths.
</enforcement>