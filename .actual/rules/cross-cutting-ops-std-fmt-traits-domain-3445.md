# Adopt std::ops and std::fmt Traits for Domain Type Testing Infrastructure: Domain Types Requiring

These rules are ALWAYS ACTIVE for all domain types in the mdtest testing framework crates (crates/mdtest/src/lib.rs, crates/mdtest/src/diagnostic.rs, crates/mdtest/src/parser.rs, and crates/mdtest/src/matcher.rs) that require range operations, custom formatting, comparison, or deref behavior.

### Rules

- **R-MDTEST-OPS-001** MUST: Domain types requiring custom display formatting MUST implement std::fmt::Display, std::fmt::Write, or std::fmt::Formatter traits as appropriate for their serialization needs.
- **R-MDTEST-OPS-002** MUST: Domain types representing text positions or ranges MUST implement std::ops::Deref to the underlying range type to enable start() and end() method access.
- **R-MDTEST-OPS-003** MUST: All domain types used in hash-based collections MUST implement both Hash and Eq traits consistently with their PartialEq implementations.
- **R-MDTEST-OPS-004** SHOULD: For types representing text positions or ranges, prefer implementing std::ops traits (Range, Deref) to enable type-safe and composable range manipulation.
- **R-MDTEST-OPS-005** SHOULD: Use Cow<'_, str> for string fields that are frequently borrowed from source text but occasionally need owned copies for test snapshots.
- **R-MDTEST-OPS-006** MAY: Use procedural macros to auto-generate trait implementations based on struct field annotations when trait implementation patterns become highly repetitive.

### Verify

```bash
# Count std::ops trait implementations
grep -r "impl.*std::ops" crates/mdtest/src/ | wc -l

# Count std::fmt trait implementations
grep -r "impl.*std::fmt" crates/mdtest/src/ | wc -l

# Count derive Debug annotations
grep -r "derive.*Debug" crates/mdtest/src/ | wc -l

# Run mdtest unit tests
cargo test --package mdtest --lib -- --test-threads=1
```

**Accept when:**
- At least 3 domain types in mdtest implement std::ops traits (Range, Deref) for range manipulation
- At least 3 domain types implement std::fmt traits (Display, Write, Formatter) for custom formatting
- All domain types used in hash-based collections implement both Hash and Eq traits
- All mdtest unit tests pass, confirming trait implementations support testing workflows

<enforcement>
Clause Code MUST NOT skip or defer verification. All domain types in scope MUST be reviewed for appropriate trait implementations before merging. Violations detected by clippy or test failures MUST be resolved or documented with explicit exception approval.
</enforcement>