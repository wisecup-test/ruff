# Adopt Optional Cache Layer Pattern for Test File Code Block Retrieval: Index Based Retrieval

These rules are ALWAYS ACTIVE for all internal APIs within the mdtest testing framework that access parsed test artifacts (code blocks, directives, file metadata) during test execution, diagnostic processing, and snapshot comparison phases.

### Rules

- **R-CACHE-001** MUST: Index-based retrieval MUST use .into() conversions when accessing typed index wrappers to maintain type safety.
- **R-CACHE-002** MUST: Use .get() for all HashMap, Vec, and collection access where the key or index may not exist.
- **R-CACHE-003** SHOULD: Prefer combinators like .and_then(), .map(), or .unwrap_or_default() over explicit match when appropriate.
- **R-CACHE-004** MUST: For sequential access patterns like index + 1, validate bounds before calling .get() or handle None gracefully.
- **R-CACHE-005** MUST: Document which artifacts are guaranteed vs optional in struct field comments to guide API consumers.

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
- All .get() call sites handle None cases explicitly or via combinators
- Struct field comments document guarantee status for all collection fields

<enforcement>
Claude Code MUST NOT skip or defer verification. All verify commands MUST pass before accepting changes to cache layer APIs. Violations detected by clippy lints MUST block CI builds. Code review MUST enforce Option handling for all cache layer access patterns.
</enforcement>