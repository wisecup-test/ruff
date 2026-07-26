# Adopt std::ops and std::fmt Traits for Domain Type Testing Infrastructure: Domain Types Use

These rules are ALWAYS ACTIVE for domain types in the mdtest testing framework crate, specifically files in `crates/mdtest/src/lib.rs`, `crates/mdtest/src/diagnostic.rs`, `crates/mdtest/src/parser.rs`, and `crates/mdtest/src/matcher.rs` that represent diagnostics, code blocks, parser state, test files, matcher results, and range/offset types used for text position tracking.

### Rules

- **R-MDTEST-TRAITS-001** SHOULD: Domain types SHOULD use `std::borrow::Cow` for string data that may be owned or borrowed to optimize memory allocation in testing scenarios.
- **R-MDTEST-TRAITS-002** SHOULD: Domain types representing text positions or ranges SHOULD implement `Deref` to the underlying range type to enable `start()` and `end()` method access.
- **R-MDTEST-TRAITS-003** SHOULD: Domain types used in range manipulation operations SHOULD implement `std::ops` traits (Range, Deref) for type-safe and composable range operations.
- **R-MDTEST-TRAITS-004** SHOULD: Domain types requiring custom formatting SHOULD implement `std::fmt` traits (Display, Write, Formatter) for consistent diagnostic output.
- **R-MDTEST-TRAITS-005** MUST: All domain types used in hash-based collections MUST implement both `Hash` and `Eq` traits consistently with their `PartialEq` implementations to maintain hash map invariants.
- **R-MDTEST-TRAITS-006** SHOULD: New domain types SHOULD start with `derive(Clone, Debug)` and add `std::ops` or `std::fmt` traits only when specific operations (range manipulation, custom formatting) are needed.
- **R-MDTEST-TRAITS-007** SHOULD: When implementing `Hash`, implementations SHOULD ensure consistency with `PartialEq` and `Eq` implementations.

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
- At least 3 domain types in mdtest implement `std::ops` traits (Range, Deref) for range manipulation
- At least 3 domain types implement `std::fmt` traits (Display, Write, Formatter) for custom formatting
- All domain types used in hash-based collections implement both `Hash` and `Eq` traits
- All mdtest unit tests pass, confirming trait implementations support testing workflows

<enforcement>
Claude Code MUST NOT skip or defer verification. All rules in this file are mandatory for code review and CI pipeline enforcement via clippy and unit tests.
</enforcement>