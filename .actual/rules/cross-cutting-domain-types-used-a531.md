# Standardize Rust derive Macros for Domain Model Type Generation: Domain Types Used

These rules are ALWAYS ACTIVE for all domain model types in `crates/mdtest/src/*.rs` modules that represent test suites, code blocks, diagnostics, parser state, and matcher results.

### Rules

- **R-DERIVE-001** MUST_NOT: Domain types used in range calculations (start(), token_range()) MUST_NOT implement Copy unless the type is trivially copyable to avoid hidden performance costs.
- **R-DERIVE-002** MUST: All domain model types in crates/mdtest/src/*.rs that represent immutable test metadata SHALL derive Clone and Debug.
- **R-DERIVE-003** MUST: Parser state types (DirectiveMap, ParserState) SHALL derive Default for zero-cost initialization.
- **R-DERIVE-004** MUST: Configuration types loaded from markdown directives (MdtestDirective, TestConfiguration) SHALL derive serde::Deserialize.
- **R-DERIVE-005** SHOULD: Document in rustdoc comments when manual trait implementations are preferred over derive macros (e.g., types with non-cloneable resources).
- **R-DERIVE-006** SHOULD: Use cargo-expand or rust-analyzer to inspect generated code and verify derived implementations match expectations.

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
  file=$(echo "$line" | cut -d: -f1)
  grep -B5 "$(echo "$line" | cut -d: -f2-)" "$file" | grep -q '#\[derive' || echo "Missing derive: $line"
done
```

**Accept when:**
- All domain model types in crates/mdtest/src/*.rs derive at least Clone and Debug
- Parser state types derive Default and configuration types derive serde::Deserialize
- Clippy passes without warnings about missing trait implementations or inefficient clones
- Test suite execution completes without performance regressions in snapshot comparison or diagnostic filtering
- No domain types used in range calculations implement Copy unless trivially copyable
- Rustdoc comments document derive macro choices for types with non-cloneable resources

<enforcement>
Claude Code MUST NOT skip or defer verification. All domain types must be audited for compliance with R-DERIVE-001 through R-DERIVE-006 before code review approval.
</enforcement>