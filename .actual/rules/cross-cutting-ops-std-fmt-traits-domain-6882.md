# Adopt std::ops and std::fmt Traits for Domain Type Testing Infrastructure: Domain Types Used

These rules are ALWAYS ACTIVE for all domain types in the mdtest testing framework crates (crates/mdtest/src/lib.rs, crates/mdtest/src/diagnostic.rs, crates/mdtest/src/parser.rs, and crates/mdtest/src/matcher.rs) that represent diagnostics, code blocks, parser state, test files, matcher results, and range/offset types used for text position tracking.

### Rules

- **R-MDTEST-TRAITS-001** MUST: Domain types used in hash-based collections or comparison operations MUST implement std::hash::Hash and std::cmp::Ordering traits.
- **R-MDTEST-TRAITS-002** MUST: Domain types representing text positions or ranges MUST implement Deref to the underlying range type to enable start() and end() method access.
- **R-MDTEST-TRAITS-003** SHOULD: When implementing new domain types, start with derive(Clone, Debug) and add std::ops or std::fmt traits only when specific operations (range manipulation, custom formatting) are needed.
- **R-MDTEST-TRAITS-004** SHOULD: Use Cow<'_, str> for string fields that are frequently borrowed from source text but occasionally need owned copies for test snapshots.
- **R-MDTEST-TRAITS-005** MUST: When implementing Hash, ensure consistency with PartialEq and Eq implementations to maintain hash map invariants.
- **R-MDTEST-TRAITS-006** SHOULD: Establish trait implementation tests that verify consistent behavior across all domain types; use property-based testing for trait laws.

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
Clause Code MUST NOT skip or defer verification. All domain types in scope MUST be reviewed for trait implementation compliance before merge. Violations detected by clippy or test failures MUST be resolved or documented with explicit exception approval from mdtest crate maintainers.
</enforcement>