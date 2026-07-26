# Adopt Rust Derive Macros for Domain Model Type Generation: Types Requiring Serialization

These rules are ALWAYS ACTIVE for all struct and enum types in the mdtest crate modules (lib.rs, diagnostic.rs, parser.rs, matcher.rs), configuration types requiring deserialization, diagnostic and error types, and data structures used in test parsing and matching logic.

### Rules

- **R-DERIVE-001** MUST: Types requiring serialization/deserialization MUST use `serde::Deserialize` and `serde::Serialize` derive macros.
- **R-DERIVE-002** MUST: All new domain types MUST use `derive(Debug, Clone)` unless there is a specific documented reason to omit them.
- **R-DERIVE-003** MUST: Configuration types that cross serialization boundaries MUST use `serde::Deserialize` and `serde::Serialize` derives.
- **R-DERIVE-004** SHOULD: Types with sensible zero-value defaults SHOULD use `#[derive(Default)]` to enable builder patterns and test fixtures.
- **R-DERIVE-005** MUST: Manual trait implementations that replace derive macros MUST include inline comments explaining why derive macros are insufficient.
- **R-DERIVE-006** MAY: Performance-critical types or types with complex generic parameters/lifetimes may use manual trait implementations when derive macros produce incorrect bounds or suboptimal code, provided benchmarks or compiler errors justify the exception.

### Verify

```bash
# Count derive macro usage across mdtest crate
grep -r "#\[derive(" crates/mdtest/src/ | wc -l

# Count manual trait implementations (excluding documented exceptions)
grep -r "impl.*Debug.*for" crates/mdtest/src/ | grep -v "// custom" | wc -l

# Run clippy to detect missing derives
cargo clippy -- -W clippy::missing_derive
```

**Accept when:**
- At least 80% of domain types use derive macros for standard traits (Debug, Clone, PartialEq)
- Manual trait implementations include inline comments explaining why derive macros are insufficient
- All configuration types use serde derive macros for serialization
- No clippy::missing_derive warnings are present in CI pipeline

<enforcement>
Clause Code MUST NOT skip or defer verification. Code review MUST block merge if manual implementations lack justification comments. CI pipeline MUST fail if clippy::missing_derive warnings are present.
</enforcement>