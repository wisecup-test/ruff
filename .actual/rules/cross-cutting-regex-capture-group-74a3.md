# Adopt Optional Cache Layer Pattern for Test File Code Block Retrieval: Regex Capture Group

These rules are ALWAYS ACTIVE for all Rust code in the mdtest crate that implements cache retrieval patterns for parsed test file structures, code blocks, directives, file references, and regex capture groups.

### Rules

- **R-CACHE-001** MUST: Use `Vec::get()` for indexed access to code block collections rather than direct indexing with `[]`.
- **R-CACHE-002** MUST: Use `HashMap::get()` or `BTreeMap::get()` for keyed access to directive and configuration caches.
- **R-CACHE-003** MUST: Handle `Option` returns with match expressions or combinators (`map`, `and_then`, `unwrap_or`) rather than `unwrap()`.
- **R-CACHE-004** SHOULD: Consider using the `?` operator with `Option` in functions that return `Option` to propagate `None` values ergonomically.
- **R-CACHE-005** MAY: Regex capture group access MAY use optional retrieval patterns when matching diagnostic output.

### Verify

```bash
# Verify .get() usage on cached collections
grep -r '\.get(' crates/mdtest/src/ | grep -E '(code_blocks|directives|files|caps)\.get\(' | wc -l

# Verify no direct indexing on cached collections
! grep -r '\[.*\]' crates/mdtest/src/*.rs | grep -E '(code_blocks|directives|files)\[' || echo 'Found direct indexing'

# Verify no unwrap/expect usage
cargo clippy -- -W clippy::unwrap_used -W clippy::expect_used 2>&1 | grep -c 'warning:' || echo '0'
```

**Accept when:**
- All cache retrieval operations in mdtest modules use `.get()` methods returning `Option` types
- No direct indexing operations found on cached collections (`code_blocks`, `directives`, `files`)
- Clippy lints for `unwrap_used` and `expect_used` produce zero warnings in mdtest crate

<enforcement>
Claude Code MUST NOT skip or defer verification. All three verification commands must pass before accepting code that modifies cache retrieval patterns. CI pipeline must fail if direct indexing is detected on cached collections or if clippy warnings for unwrap/expect usage are present.
</enforcement>