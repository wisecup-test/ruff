# Enforce Public API Surface Contracts Through Explicit Visibility Markers: Public Functions Explicitly

These rules are ALWAYS ACTIVE for all Rust modules defining public APIs (lib.rs, parser.rs, matcher.rs) and functions serving as entry points for external consumers.

### Rules

- **R-PUB-001** MUST: All public API functions MUST be explicitly marked with 'pub' visibility modifier.
- **R-PUB-002** MUST: All public functions MUST be documented with rustdoc comments including examples, parameters, return values, and error conditions.
- **R-PUB-003** SHOULD: Organize modules with clear separation: public API functions at module root, internal helpers in private submodules or marked without 'pub'.
- **R-PUB-004** SHOULD: Consider using 'pub(crate)' for functions that need visibility within the crate but should not be exposed externally.

### Verify

```bash
# Count public functions across scope
grep -r 'pub fn' crates/mdtest/src/ | wc -l

# Verify explicit pub fn patterns in target modules
rg '^pub fn' crates/mdtest/src/lib.rs crates/mdtest/src/parser.rs crates/mdtest/src/matcher.rs

# Check documentation completeness
cargo doc --no-deps --document-private-items 2>&1 | grep -i warning
```

**Accept when:**
- All public API functions are explicitly marked with 'pub' visibility modifier
- Grep commands identify consistent use of 'pub fn' patterns across lib.rs, parser.rs, and matcher.rs
- Cargo doc generates documentation without warnings for public API surface
- All public functions have rustdoc comments with parameter and return value documentation

<enforcement>
Claude Code MUST NOT skip or defer verification. Pull requests exposing new public APIs without documentation are blocked. Clippy warnings for missing_docs on public items are treated as CI failures.
</enforcement>