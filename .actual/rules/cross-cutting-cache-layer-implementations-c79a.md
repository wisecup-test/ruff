# Adopt Optional Cache Layer Pattern for Test File Code Block Retrieval: Cache Layer Implementations

These rules are ALWAYS ACTIVE for all cache layer implementations within the mdtest crate that provide access to parsed test artifacts (code blocks, directives, file metadata) through optional retrieval patterns.

### Rules

- **R-CACHE-001** MUST: Cache layer implementations MUST return Option types to signal presence or absence of requested artifacts without panicking.
- **R-CACHE-002** MUST: Use .get() for all HashMap, Vec, and collection access where the key or index may not exist.
- **R-CACHE-003** SHOULD: Prefer combinators like .and_then(), .map(), or .unwrap_or_default() over explicit match when appropriate.
- **R-CACHE-004** MUST: For sequential access patterns like index + 1, validate bounds before calling .get() or handle None gracefully.
- **R-CACHE-005** SHOULD: Document which artifacts are guaranteed vs optional in struct field comments to guide API consumers.

### Verify

```bash
# Count .get() usage on cache layer collections
grep -r '\.get(' crates/mdtest/src/ | grep -E '(code_blocks|files|directives)' | wc -l

# Verify no direct indexing on cache layer collections
grep -r '\[.*\]' crates/mdtest/src/ | grep -v '.get(' | grep -E '(code_blocks|files|directives)' || echo 'No direct indexing found'

# Run clippy with unwrap/expect lints enabled
cargo clippy --package mdtest -- -D clippy::unwrap_used -D clippy::expect_used
```

**Accept when:**
- All cache layer collection access uses .get() methods returning Option types
- No direct indexing with [] operator on code_blocks, files, or directives collections
- Clippy passes with unwrap_used and expect_used lints enabled for mdtest crate
- Integration tests cover None cases for all .get() call sites
- Code review checklist confirms Option handling for cache layer access

<enforcement>
Claude Code MUST NOT skip or defer verification. All cache layer implementations MUST be checked against these rules before acceptance. Violations in unwrap/expect usage or direct indexing patterns are blocking issues.
</enforcement>