# Adopt std::ops and std::fmt Traits for Domain Type Testing Infrastructure: Domain Types Requiring

These rules are ALWAYS ACTIVE for domain types in the mdtest testing framework crate, specifically files in `crates/mdtest/src/lib.rs`, `crates/mdtest/src/diagnostic.rs`, `crates/mdtest/src/parser.rs`, and `crates/mdtest/src/matcher.rs` that represent diagnostics, code blocks, parser state, test files, matcher results, and range/offset types used for text position tracking.

### Rules

- **R-MDTEST-OPS-001** SHOULD: Domain types requiring lazy initialization SHOULD use `std::sync::LazyLock` for thread-safe deferred computation.
- **R-MDTEST-OPS-002** SHOULD: Domain types representing text positions or ranges SHOULD implement `Deref` to the underlying range type to enable `start()` and `end()` method access.
- **R-MDTEST-OPS-003** SHOULD: Domain types used in range manipulation operations SHOULD implement `std::ops` traits (Range, Deref) for type-safe and composable range operations.
- **R-MDTEST-OPS-004** SHOULD: Domain types requiring custom formatting SHOULD implement `std::fmt` traits (Display, Write, Formatter) for consistent diagnostic output.
- **R-MDTEST-OPS-005** MUST: All domain types used in hash-based collections MUST implement both `Hash` and `Eq` traits consistently with `PartialEq` implementations to maintain hash map invariants.
- **R-MDTEST-OPS-006** SHOULD: String fields that are frequently borrowed from source text but occasionally need owned copies for test snapshots SHOULD use `Cow<'_, str>` for memory efficiency.
- **R-MDTEST-OPS-007** SHOULD: New domain types SHOULD start with `derive(Clone, Debug)` and add `std::ops` or `std::fmt` traits only when specific operations (range manipulation, custom formatting) are needed.
- **R-MDTEST-OPS-008** MAY: Procedural macros MAY be used to auto-generate trait implementations based on struct field annotations to reduce boilerplate when trait implementation patterns become highly repetitive.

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
- At least 3 domain types in mdtest implement `std::ops` traits (Range, Deref) for range manipulation
- At least 3 domain types implement `std::fmt` traits (Display, Write, Formatter) for custom formatting
- All domain types used in hash-based collections implement both `Hash` and `Eq` traits
- All mdtest unit tests pass, confirming trait implementations support testing workflows

<enforcement>
Claude Code MUST NOT skip or defer verification. All rules MUST be checked during code review and CI pipeline execution. Violations MUST be addressed via PR comments requesting trait implementations or test failures when domain types lack required traits.
</enforcement>