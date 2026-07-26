# Adopt Optional Cache Layer Pattern for Test File Code Block Retrieval: Code Block Retrieval

These rules are ALWAYS ACTIVE for all Rust code in the mdtest crate that implements domain models for test file parsing, code block retrieval, and cached structure access.

### Rules

- **R-CC85-001** MUST: Code block retrieval from test file caches MUST handle out-of-bounds indices gracefully using .get(index) rather than direct indexing with [].
- **R-CC85-002** MUST: Use Vec::get() for indexed access to code block collections rather than direct indexing.
- **R-CC85-003** MUST: Use HashMap::get() or BTreeMap::get() for keyed access to directive and configuration caches.
- **R-CC85-004** MUST: Handle Option returns with match expressions or combinators (map, and_then, unwrap_or) rather than unwrap().
- **R-CC85-005** SHOULD: Consider using the ? operator with Option in functions that return Option to propagate None values ergonomically.
- **R-CC85-006** MUST NOT: Use direct indexing operations on cached collections (code_blocks, directives, files).
- **R-CC85-007** MUST NOT: Use .unwrap() or .expect() on Option returns from cache retrieval without explicit justification in code comments.

### Verify

```bash
# Verify .get() usage on cache collections
grep -r '\.get(' crates/mdtest/src/ | grep -E '(code_blocks|directives|files|caps)\.get\(' | wc -l

# Verify no direct indexing on cached collections
! grep -r '\[.*\]' crates/mdtest/src/*.rs | grep -E '(code_blocks|directives|files)\[' || echo 'Found direct indexing'

# Verify clippy lints for unwrap_used and expect_used
cargo clippy -- -W clippy::unwrap_used -W clippy::expect_used 2>&1 | grep -c 'warning:' || echo '0'
```

**Accept when:**
- All cache retrieval operations in mdtest modules use .get() methods returning Option types
- No direct indexing operations found on cached collections (code_blocks, directives, files)
- Clippy lints for unwrap_used and expect_used produce zero warnings in mdtest crate

<enforcement>
Claude Code MUST NOT skip or defer verification. All three verify commands must pass before accepting code changes that touch cache retrieval patterns. Violations in core domain model modules (lib.rs, parser.rs, matcher.rs) are blocking.
</enforcement>