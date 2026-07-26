# Enforce Public API Surface Contracts Through Explicit Visibility Markers: Internal Implementation Details

These rules are ALWAYS ACTIVE for all Rust modules defining public APIs (lib.rs, parser.rs, matcher.rs) and functions serving as entry points for external consumers.

### Rules

- **R-API-001** MUST NOT: Internal implementation details MUST NOT be exposed through public API surface.
- **R-API-002** MUST: All functions intended as public API entry points MUST be explicitly marked with 'pub' visibility modifier.
- **R-API-003** MUST: Public functions MUST be documented with rustdoc comments including examples, parameters, return values, and error conditions.
- **R-API-004** SHOULD: Organize modules with clear separation: public API functions at module root, internal helpers in private submodules or marked without 'pub'.
- **R-API-005** SHOULD: Consider using 'pub(crate)' for functions that need visibility within the crate but should not be exposed externally.
- **R-API-006** MAY: Experimental APIs may use 'pub' with explicit unstable markers and documentation warnings.

### Verify

```bash
# Count public functions across scope
grep -r 'pub fn' crates/mdtest/src/ | wc -l

# Verify explicit pub fn patterns in key modules
rg '^pub fn' crates/mdtest/src/lib.rs crates/mdtest/src/parser.rs crates/mdtest/src/matcher.rs

# Check for documentation warnings
cargo doc --no-deps --document-private-items 2>&1 | grep -i warning
```

**Accept when:**
- All public API functions are explicitly marked with 'pub' visibility modifier
- Grep commands identify consistent use of 'pub fn' patterns across lib.rs, parser.rs, and matcher.rs
- Cargo doc generates documentation without warnings for public API surface
- No internal implementation details are exposed through public function signatures or return types
- Public functions include complete rustdoc documentation

<enforcement>
Clause Code MUST NOT skip or defer verification. All public API functions must pass documentation and visibility checks before acceptance.
</enforcement>