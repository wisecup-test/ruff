# Adopt std::ops and std::fmt Traits for Domain Type Testing Infrastructure: Domain Types Implement

These rules are ALWAYS ACTIVE for all domain types in the mdtest testing framework crates (crates/mdtest/src/lib.rs, crates/mdtest/src/diagnostic.rs, crates/mdtest/src/parser.rs, and crates/mdtest/src/matcher.rs) that represent diagnostics, code blocks, parser state, test files, matcher results, and range/offset types used in text position tracking.

### Rules

- **R-MDTEST-TRAITS-001** MUST: Domain types representing text positions or ranges SHALL implement `std::ops::Deref` to enable `start()` and `end()` method access on the underlying range type.
- **R-MDTEST-TRAITS-002** MUST: All domain types used in hash-based collections (HashMap, HashSet) SHALL implement both `std::hash::Hash` and `std::cmp::Eq` traits with implementations consistent with `PartialEq`.
- **R-MDTEST-TRAITS-003** SHOULD: Domain types used in diagnostic matching and snapshot comparison workflows SHOULD implement `std::fmt::Display` for custom formatting.
- **R-MDTEST-TRAITS-004** MAY: Domain types MAY implement `std::fmt::LowerHex` for hexadecimal formatting when representing hashes, signatures, or binary data.
- **R-MDTEST-TRAITS-005** SHOULD: String fields in domain types that are frequently borrowed from source text but occasionally need owned copies for test snapshots SHOULD use `std::borrow::Cow<'_, str>` rather than owned `String` or borrowed `&str` alone.
- **R-MDTEST-TRAITS-006** MUST: New domain types SHALL start with `derive(Clone, Debug)` and add `std::ops` or `std::fmt` traits only when specific operations (range manipulation, custom formatting) are needed.

### Verify

```bash
# Count std::ops trait implementations
grep -r "impl.*std::ops" crates/mdtest/src/ | wc -l

# Count std::fmt trait implementations
grep -r "impl.*std::fmt" crates/mdtest/src/ | wc -l

# Count derive(Debug) annotations
grep -r "derive.*Debug" crates/mdtest/src/ | wc -l

# Run mdtest unit tests
cargo test --package mdtest --lib -- --test-threads=1
```

**Accept when:**
- At least 3 domain types in mdtest implement `std::ops` traits (Range, Deref) for range manipulation
- At least 3 domain types implement `std::fmt` traits (Display, Write, Formatter) for custom formatting
- All domain types used in hash-based collections implement both Hash and Eq traits
- All mdtest unit tests pass, confirming trait implementations support testing workflows
- No clippy warnings for missing trait implementations on types used in trait-bounded contexts

<enforcement>
Claude Code MUST NOT skip or defer verification. All trait implementations for domain types in scope MUST be verified before accepting changes. Code review MUST confirm appropriate std::ops and std::fmt traits are implemented. CI pipeline MUST run cargo clippy to detect missing trait implementations. Unit tests MUST verify trait implementation behavior.
</enforcement>