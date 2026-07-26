# Enforce Public API Surface Contracts Through Explicit Visibility Markers: Public Functions Maintain

These rules are ALWAYS ACTIVE for all Rust modules defining public APIs (lib.rs, parser.rs, matcher.rs) and functions serving as entry points for external consumers across the mdtest crate.

### Rules

- **R-PUB-001** MUST: Public API functions MUST maintain stable contracts across module boundaries.
- **R-PUB-002** MUST: All functions intended as public API entry points MUST be explicitly marked with the 'pub' visibility modifier.
- **R-PUB-003** MUST: Public functions MUST be documented with rustdoc comments including examples, parameters, return values, and error conditions.
- **R-PUB-004** SHOULD: Use 'pub(crate)' for functions that need visibility within the crate but should not be exposed externally.
- **R-PUB-005** SHOULD: Organize modules with clear separation: public API functions at module root, internal helpers in private submodules or marked without 'pub'.

### Verify

```bash
# Count public functions across mdtest modules
grep -r 'pub fn' crates/mdtest/src/ | wc -l

# Verify explicit pub fn patterns in key modules
rg '^pub fn' crates/mdtest/src/lib.rs crates/mdtest/src/parser.rs crates/mdtest/src/matcher.rs

# Check documentation completeness
cargo doc --no-deps --document-private-items 2>&1 | grep -i warning
```

**Accept when:**
- All public API functions are explicitly marked with 'pub' visibility modifier
- Grep commands identify consistent use of 'pub fn' patterns across lib.rs, parser.rs, and matcher.rs
- Cargo doc generates documentation without warnings for public API surface
- Public functions include rustdoc comments with parameters, return values, and error conditions
- Internal helper functions are either private or marked with 'pub(crate)' where appropriate

<enforcement>
Claude Code MUST NOT skip or defer verification. All public API functions must be explicitly marked and documented before acceptance.
</enforcement>