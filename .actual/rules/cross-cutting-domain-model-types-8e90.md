# Adopt Rust Derive Macros for Domain Model Type Generation: Domain Model Types

These rules are ALWAYS ACTIVE for all struct and enum types in the mdtest crate modules (lib.rs, diagnostic.rs, parser.rs, matcher.rs), configuration types requiring deserialization, diagnostic and error types, and data structures used in test parsing and matching logic.

### Rules

- **R-DERIVE-001** MUST: Domain model types MUST use Rust derive macros to generate standard trait implementations (Clone, Debug, Default, PartialEq, Eq, Hash) rather than manual implementations.
- **R-DERIVE-002** MUST: Configuration types that cross serialization boundaries MUST use serde::Deserialize/Serialize derives.
- **R-DERIVE-003** SHOULD: Start with derive(Debug, Clone) for all new domain types unless there is a specific reason to omit them.
- **R-DERIVE-004** SHOULD: Use #[derive(Default)] for types with sensible zero-value defaults to enable builder patterns and test fixtures.
- **R-DERIVE-005** MUST: Manual trait implementations MUST include inline comments explaining why derive macros are insufficient.
- **R-DERIVE-006** MAY: Custom trait implementations are permitted only for types requiring custom business logic, validation, or performance optimization where benchmarks show measurable improvement.

### Verify

```bash
# Count derive macro usage
grep -r "#\[derive(" crates/mdtest/src/ | wc -l

# Count manual trait implementations (excluding documented custom implementations)
grep -r "impl.*Debug.*for" crates/mdtest/src/ | grep -v "// custom" | wc -l

# Run clippy to detect missing derives
cargo clippy -- -W clippy::missing_derive
```

**Accept when:**
- At least 80% of domain types use derive macros for standard traits (Debug, Clone, PartialEq)
- Manual trait implementations include inline comments explaining why derive macros are insufficient
- All configuration types use serde derive macros for serialization
- Clippy lint (clippy::missing_derive) produces no warnings in CI pipeline

<enforcement>
Clause Code MUST NOT skip or defer verification. Code review MUST block merge if manual implementations lack justification comments. CI pipeline MUST fail if clippy::missing_derive warnings are present.
</enforcement>