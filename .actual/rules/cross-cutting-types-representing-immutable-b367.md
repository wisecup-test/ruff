# Standardize Rust derive Macros for Domain Model Type Generation: Types Representing Immutable

These rules are ALWAYS ACTIVE for all domain model types in `crates/mdtest/src/*.rs` that represent immutable test metadata, test suites, code blocks, diagnostics, parser state, and matcher results.

### Rules

- **R-DERIVE-001** MUST: All domain model types representing immutable test metadata in crates/mdtest/src/*.rs SHALL derive at least `Clone` and `Debug`.
- **R-DERIVE-002** MUST: Parser state types (DirectiveMap, ParserState) SHALL derive `Default` for zero-cost initialization.
- **R-DERIVE-003** MUST: Configuration types loaded from markdown directives (MdtestDirective, TestConfiguration) SHALL derive `serde::Deserialize`.
- **R-DERIVE-004** MAY: Types representing immutable test metadata MAY derive additional traits (Hash, Eq, Ord) when used as map keys or in sorted collections.
- **R-DERIVE-005** MUST: Manual trait implementations for domain types SHALL be documented in type-level rustdoc comments with justification and reference to this ADR.
- **R-DERIVE-006** MUST: New domain types added to crates/mdtest/src/*.rs MUST include derive macro justification in code review comments if deviating from R-DERIVE-001, R-DERIVE-002, or R-DERIVE-003.

### Verify

```bash
# Count derive macro usage across domain model files
grep -r '#\[derive(' crates/mdtest/src/*.rs | grep -E '(Clone|Debug|Default|Deserialize)' | wc -l

# Check for clippy warnings about missing trait methods
cargo clippy --package mdtest -- -D clippy::missing_trait_methods

# Inspect generated code to verify derived implementations
cargo expand --package mdtest | grep -A 5 '#\[derive('

# Run test suite to verify no regressions
cargo test --package mdtest --lib -- --nocapture 2>&1 | grep -i 'derive'

# Audit for types lacking required derives
grep -E 'pub struct|pub enum' crates/mdtest/src/*.rs | while read line; do
  type_name=$(echo "$line" | awk '{print $3}' | cut -d'{' -f1)
  if ! grep -B 1 "$type_name" crates/mdtest/src/*.rs | grep -q '#\[derive'; then
    echo "WARNING: $type_name may lack required derives"
  fi
done
```

**Accept when:**
- All domain model types in crates/mdtest/src/*.rs derive at least Clone and Debug
- Parser state types derive Default and configuration types derive serde::Deserialize
- Clippy passes without warnings about missing trait implementations or inefficient clones
- Test suite execution completes without performance regressions in snapshot comparison or diagnostic filtering
- Code review checklist confirms derive macro choices are documented for all new domain types
- No domain types in scope lack required derive macros (Clone, Debug) unless documented with exception rationale

<enforcement>
Claude Code MUST NOT skip or defer verification. All domain model types in scope MUST be audited for compliance with R-DERIVE-001 through R-DERIVE-006. CI build failures due to missing derive macros MUST be resolved before merge. Code review MUST block merge if new domain types lack required derives or documentation.
</enforcement>