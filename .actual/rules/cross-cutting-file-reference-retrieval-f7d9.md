# Adopt Optional Cache Layer Pattern for Test File Code Block Retrieval: File Reference Retrieval

These rules are ALWAYS ACTIVE for all cache retrieval operations in the mdtest crate, particularly for code block collections, directive maps, file references, and regex captures.

### Rules

- **R-CACHE-001** SHOULD: File reference retrieval from test suite caches SHOULD return Option types to handle missing file scenarios.
- **R-CACHE-002** MUST: Use Vec::get() for indexed access to code block collections rather than direct indexing with [].
- **R-CACHE-003** MUST: Use HashMap::get() or BTreeMap::get() for keyed access to directive and configuration caches.
- **R-CACHE-004** MUST: Handle Option returns with match expressions or combinators (map, and_then, unwrap_or) rather than unwrap().
- **R-CACHE-005** MAY: Consider using the ? operator with Option in functions that return Option to propagate None values ergonomically.
- **R-CACHE-006** MUST: Enforce clippy lints (unwrap_used, expect_used) in CI and document proper Option handling patterns.
- **R-CACHE-007** MUST: Implement comprehensive logging/tracing for cache misses and establish testing patterns that verify error paths.
- **R-CACHE-008** MUST: Document pattern in architecture guidelines and include in code review checklist for new domain model implementations.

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
- All cache retrieval operations in mdtest modules use .get() methods returning Option types
- No direct indexing operations found on cached collections (code_blocks, directives, files)
- Clippy lints for unwrap_used and expect_used produce zero warnings in mdtest crate

<enforcement>
Claude Code MUST NOT skip or defer verification. CI pipeline MUST fail if direct indexing is detected on cached collections. Clippy warnings for unwrap/expect usage MUST be treated as errors in CI. Code review MUST block merge if optional retrieval patterns are not followed. Exceptions require explicit justification in code comments and architecture review approval for core domain model modules.
</enforcement>