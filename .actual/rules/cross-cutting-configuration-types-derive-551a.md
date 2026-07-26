# Standardize Rust derive Macros for Domain Model Type Generation: Configuration Types Derive

These rules are ALWAYS ACTIVE for all domain model types in `crates/mdtest/src/*.rs` modules representing test suites, code blocks, diagnostics, parser state, and matcher results.

### Rules

- **R-CONFIG-001** SHOULD: Configuration types SHOULD derive `serde::Deserialize` to support declarative test suite configuration from markdown directives.
- **R-CONFIG-002** MUST: All domain model types in scope MUST derive at least `Clone` and `Debug` for snapshot operations and diagnostic output.
- **R-CONFIG-003** SHOULD: Parser state types SHOULD derive `Default` for zero-cost initialization.
- **R-CONFIG-004** MUST NOT: Do not derive traits on foreign types from `ruff_db`, `ruff_python_ast`, `ruff_source_file`, or `std` library.
- **R-CONFIG-005** MAY: Manually implement `Clone`, `Debug`, `Default`, or `Deserialize` when domain types contain non-cloneable resources (file handles, database connections) or require specialized behavior; document rationale in type-level rustdoc comments with reference to this ADR.

### Verify

```bash
# Count derive macro usage across domain model files
grep -r '#\[derive(' crates/mdtest/src/*.rs | grep -E '(Clone|Debug|Default|Deserialize)' | wc -l

# Check for clippy warnings about missing trait implementations
cargo clippy --package mdtest -- -D clippy::missing_trait_methods

# Run test suite and check for derive-related issues
cargo test --package mdtest --lib -- --nocapture 2>&1 | grep -i 'derive'

# Verify all domain types have required derives
grep -E '^(pub )?struct|^(pub )?enum' crates/mdtest/src/*.rs | while read line; do
  file=$(echo "$line" | cut -d: -f1)
  type_name=$(echo "$line" | grep -oE '(struct|enum) [A-Za-z_][A-Za-z0-9_]*' | cut -d' ' -f2)
  grep -B5 "(struct|enum) $type_name" "$file" | grep -q '#\[derive' || echo "Missing derive: $type_name in $file"
done
```

**Accept when:**
- All domain model types in `crates/mdtest/src/*.rs` derive at least `Clone` and `Debug`
- Parser state types derive `Default` and configuration types derive `serde::Deserialize`
- Clippy passes without warnings about missing trait implementations or inefficient clones
- Test suite execution completes without performance regressions in snapshot comparison or diagnostic filtering
- No derive macros appear on foreign types from `ruff_db`, `ruff_python_ast`, `ruff_source_file`, or `std`
- Manual trait implementations are documented in type-level rustdoc comments with exception rationale

<enforcement>
Claude Code MUST NOT skip or defer verification. All domain model types in scope MUST be checked for required derive macros before accepting changes. Performance regression tests MUST flag expensive clone operations in hot paths. Code review MUST block merge if new domain types do not document derive macro choices or lack required derives without documented exception.
</enforcement>