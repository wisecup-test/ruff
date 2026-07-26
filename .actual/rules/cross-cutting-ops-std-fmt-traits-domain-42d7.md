# Adopt std::ops and std::fmt Traits for Domain Type Testing Infrastructure: Domain Types Derive

These rules are ALWAYS ACTIVE for domain types in the mdtest testing framework crate, specifically files in `crates/mdtest/src/` including `lib.rs`, `diagnostic.rs`, `parser.rs`, and `matcher.rs` that represent test diagnostics, code blocks, parser state, test files, matcher results, and range/offset types used for text position tracking.

### Rules

- **R-MDTEST-TRAITS-001** SHOULD: Domain types SHOULD derive standard traits (Clone, Debug, Default) where semantically appropriate to support testing and debugging workflows.
- **R-MDTEST-TRAITS-002** SHOULD: For types representing text positions or ranges, implement Deref to the underlying range type to enable start() and end() method access.
- **R-MDTEST-TRAITS-003** SHOULD: Use Cow<'_, str> for string fields that are frequently borrowed from source text but occasionally need owned copies for test snapshots.
- **R-MDTEST-TRAITS-004** SHOULD: When implementing Hash, ensure consistency with PartialEq and Eq implementations to maintain hash map invariants.
- **R-MDTEST-TRAITS-005** MUST: All domain types used in hash-based collections MUST implement both Hash and Eq traits.
- **R-MDTEST-TRAITS-006** MUST: Domain types that use range operations (start(), token_range()) MUST implement appropriate std::ops traits (Range, Deref).
- **R-MDTEST-TRAITS-007** MUST: Domain types requiring custom formatting MUST implement appropriate std::fmt traits (Display, Write, Formatter).

### Verify

```bash
# Count std::ops trait implementations
grep -r "impl.*std::ops" crates/mdtest/src/ | wc -l

# Count std::fmt trait implementations
grep -r "impl.*std::fmt" crates/mdtest/src/ | wc -l

# Count Debug derive annotations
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
Clause Code MUST NOT skip or defer verification. Trait implementation verification is mandatory before accepting changes to domain types in the mdtest crate. Violations are handled via PR comments requesting trait implementations, clippy warnings escalated to errors, and test failures. Exceptions require documentation in code comments and approval from mdtest crate maintainers.
</enforcement>