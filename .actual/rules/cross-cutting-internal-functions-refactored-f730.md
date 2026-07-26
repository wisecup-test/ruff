# Enforce Public API Surface Contracts Through Explicit Visibility Markers: Internal Functions Refactored

These rules are ALWAYS ACTIVE for all Rust modules defining public APIs (lib.rs, parser.rs, matcher.rs) and functions serving as entry points for external consumers within the mdtest crate.

### Rules

- **R-API-001** MUST: All functions intended as public API entry points SHALL be explicitly marked with the `pub` visibility modifier.
- **R-API-002** MUST: Internal helper functions and utilities not exposed through public API SHALL NOT be marked `pub`.
- **R-API-003** SHOULD: Consider using `pub(crate)` for functions that need visibility within the crate but should not be exposed externally.
- **R-API-004** MUST: All public-facing functions SHALL be documented with rustdoc comments including examples, parameters, return values, and error conditions.
- **R-API-005** SHOULD: Organize modules with clear separation: public API functions at module root, internal helpers in private submodules or marked without `pub`.
- **R-API-006** MAY: Internal functions MAY be refactored without external impact when properly encapsulated behind public API boundaries.

### Verify

```bash
# Count public functions across target modules
grep -r 'pub fn' crates/mdtest/src/ | wc -l

# List all public functions in key modules
rg '^pub fn' crates/mdtest/src/lib.rs crates/mdtest/src/parser.rs crates/mdtest/src/matcher.rs

# Verify documentation completeness
cargo doc --no-deps --document-private-items 2>&1 | grep -i warning
```

**Accept when:**
- All public API functions are explicitly marked with `pub` visibility modifier
- Grep commands identify consistent use of `pub fn` patterns across lib.rs, parser.rs, and matcher.rs
- Cargo doc generates documentation without warnings for public API surface
- Public functions include rustdoc comments with parameters, return values, and error conditions
- Internal helper functions are not marked `pub` unless intentionally exposed

<enforcement>
Claude Code MUST NOT skip or defer verification. All public API functions must be explicitly marked and documented before acceptance.
</enforcement>