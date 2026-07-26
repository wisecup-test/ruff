# Standardize Rust derive Macros for Domain Model Type Generation: Parser State Types

These rules are ALWAYS ACTIVE for all domain model types in `crates/mdtest/src/*.rs` modules representing test suites, code blocks, diagnostics, parser state, and matcher results.

### Rules

- **R-DERIVE-001** MUST: All domain model types in crates/mdtest/src/*.rs that represent immutable test metadata SHALL derive Clone and Debug.
- **R-DERIVE-002** SHOULD: Parser state types (DirectiveMap, ParserState) SHOULD derive Default to provide zero-cost initialization for directive maps and configuration structures.
- **R-DERIVE-003** SHOULD: Configuration types loaded from markdown directives SHOULD derive serde::Deserialize to enable configuration deserialization.
- **R-DERIVE-004** MUST: Domain types containing non-cloneable resources (file handles, database connections) that require manual lifecycle management are EXEMPT from automatic derive requirements and MUST document this exception in rustdoc comments with reference to EXC-001.
- **R-DERIVE-005** SHOULD: Manual trait implementations SHOULD be preferred over derive macros only when domain types require specialized behavior (custom Debug output that redacts sensitive data, Clone that performs shallow copies, or performance-critical optimizations).

### Verify

```bash
# Count derive macro usage across domain model files
grep -r '#\[derive(' crates/mdtest/src/*.rs | grep -E '(Clone|Debug|Default|Deserialize)' | wc -l

# Check for clippy warnings about missing trait methods
cargo clippy --package mdtest -- -D clippy::missing_trait_methods

# Run test suite and check for derive-related issues
cargo test --package mdtest --lib -- --nocapture 2>&1 | grep -i 'derive'

# Verify all domain types have required derives
grep -r 'pub struct\|pub enum' crates/mdtest/src/*.rs | grep -v '#\[derive' | head -20
```

**Accept when:**
- All domain model types in crates/mdtest/src/*.rs derive at least Clone and Debug
- Parser state types derive Default and configuration types derive serde::Deserialize
- Clippy passes without warnings about missing trait implementations or inefficient clones
- Test suite execution completes without performance regressions in snapshot comparison or diagnostic filtering
- Any exceptions to derive requirements are documented in type-level rustdoc comments with reference to this ADR

<enforcement>
Claude Code MUST NOT skip or defer verification. All new domain types added to crates/mdtest/src/*.rs MUST include appropriate derive macros or documented exceptions before code review approval.
</enforcement>