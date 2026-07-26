# Adopt std::ops and std::fmt Traits for Domain Type Testing Infrastructure: Domain Types Representing

These rules are ALWAYS ACTIVE for all domain types in the mdtest testing framework crates (crates/mdtest/src/lib.rs, crates/mdtest/src/diagnostic.rs, crates/mdtest/src/parser.rs, and crates/mdtest/src/matcher.rs) that represent ranges, offsets, positions, diagnostics, code blocks, parser state, test files, and matcher results.

### Rules

- **R-MDTEST-OPS-001** MUST: Domain types representing ranges, offsets, or positions MUST implement std::ops::Range or std::ops::Deref traits to enable consistent range manipulation and start() method access.
- **R-MDTEST-OPS-002** MUST: All domain types used in hash-based collections MUST implement both Hash and Eq traits consistently with their PartialEq implementations.
- **R-MDTEST-OPS-003** SHOULD: Domain types representing text positions or ranges SHOULD implement Deref to the underlying range type to enable start() and end() method access.
- **R-MDTEST-OPS-004** SHOULD: String fields that are frequently borrowed from source text but occasionally need owned copies for test snapshots SHOULD use Cow<'_, str>.
- **R-MDTEST-OPS-005** SHOULD: New domain types SHOULD start with derive(Clone, Debug) and add std::ops or std::fmt traits only when specific operations (range manipulation, custom formatting) are needed.
- **R-MDTEST-OPS-006** MAY: Procedural macros MAY be used to auto-generate trait implementations based on struct field annotations to reduce boilerplate when trait implementation patterns become highly repetitive.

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
- Trait implementation tests verify consistent behavior across all domain types

<enforcement>
Clause MUST NOT skip or defer verification. Code review MUST verify that new domain types implement appropriate std::ops and std::fmt traits. CI pipeline MUST run cargo clippy to detect missing trait implementations. Unit tests MUST verify trait implementation behavior. Violations trigger PR comments requesting trait implementations, clippy warnings escalated to errors, or test failures. Exceptions require code comments and maintainer approval.
</enforcement>