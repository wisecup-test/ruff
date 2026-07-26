# Adopt Optional Cache Layer Pattern for Test File Code Block Retrieval: Directive Lookups Cached

These rules are ALWAYS ACTIVE for all Rust code in the mdtest crate that implements domain models for test file parsing, directive caching, and code block retrieval.

### Rules

- **R-CACHE-001** SHOULD: Directive lookups from cached configuration SHOULD use HashMap::get() or equivalent optional access patterns.
- **R-CACHE-002** MUST: Use Vec::get() for indexed access to code block collections rather than direct indexing with [].
- **R-CACHE-003** MUST: Use HashMap::get() or BTreeMap::get() for keyed access to directive and configuration caches.
- **R-CACHE-004** SHOULD: Handle Option returns with match expressions or combinators (map, and_then, unwrap_or) rather than unwrap().
- **R-CACHE-005** MAY: Consider using the ? operator with Option in functions that return Option to propagate None values ergonomically.
- **R-CACHE-006** MUST NOT: Use direct indexing operations on cached collections (code_blocks, directives, files).
- **R-CACHE-007** MUST NOT: Use .unwrap() or .expect() on Option returns from cache retrieval without explicit justification in code comments.

### Verify

```bash
# Verify .get() usage on cached collections
grep -r '\.get(' crates/mdtest/src/ | grep -E '(code_blocks|directives|files|caps)\.get\(' | wc -l

# Verify no direct indexing on cached collections
! grep -r '\[.*\]' crates/mdtest/src/*.rs | grep -E '(code_blocks|directives|files)\[' || echo 'Found direct indexing'

# Verify clippy lints for unwrap/expect usage
cargo clippy -- -W clippy::unwrap_used -W clippy::expect_used 2>&1 | grep -c 'warning:' || echo '0'
```

**Accept when:**
- All cache retrieval operations in mdtest modules use .get() methods returning Option types
- No direct indexing operations found on cached collections (code_blocks, directives, files)
- Clippy lints for unwrap_used and expect_used produce zero warnings in mdtest crate

<enforcement>
Claude Code MUST NOT skip or defer verification. CI pipeline MUST fail if direct indexing is detected on cached collections. Clippy warnings for unwrap/expect usage MUST be treated as errors. Code review MUST block merge if optional retrieval patterns are not followed. Exceptions require explicit justification in code comments and architecture review approval for core domain model modules.
</enforcement>