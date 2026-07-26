# Enforce Public API Surface Contracts Through Explicit Visibility Markers: Module Boundaries Separate

These rules are ALWAYS ACTIVE for all Rust modules defining public APIs, particularly lib.rs, parser.rs, and matcher.rs in the mdtest crate, and any functions serving as entry points for external consumers.

### Rules

- **R-API-001** SHOULD: Module boundaries SHOULD separate public contracts from private implementation.
- **R-API-002** MUST: All functions intended as public API entry points MUST be explicitly marked with the 'pub' visibility modifier.
- **R-API-003** SHOULD: Public functions SHOULD be organized with clear separation—public API functions at module root, internal helpers in private submodules or marked without 'pub'.
- **R-API-004** SHOULD: Public functions SHOULD be documented with rustdoc comments including examples, parameters, return values, and error conditions.
- **R-API-005** MAY: Consider using 'pub(crate)' for functions that need visibility within the crate but should not be exposed externally.

### Verify

```bash
# Count public functions across target modules
grep -r 'pub fn' crates/mdtest/src/ | wc -l

# Verify explicit 'pub fn' patterns in key modules
rg '^pub fn' crates/mdtest/src/lib.rs crates/mdtest/src/parser.rs crates/mdtest/src/matcher.rs

# Check documentation completeness
cargo doc --no-deps --document-private-items 2>&1 | grep -i warning
```

**Accept when:**
- All public API functions are explicitly marked with 'pub' visibility modifier
- Grep commands identify consistent use of 'pub fn' patterns across lib.rs, parser.rs, and matcher.rs
- Cargo doc generates documentation without warnings for public API surface
- Public functions include rustdoc comments with parameters, return values, and error conditions
- Internal helper functions are either in private submodules or lack 'pub' markers

<enforcement>
Clause Code MUST NOT skip or defer verification. All public API functions must be explicitly marked and documented. Pull requests exposing new public APIs without documentation are blocked. Clippy warnings for missing_docs on public items are treated as CI failures.
</enforcement>