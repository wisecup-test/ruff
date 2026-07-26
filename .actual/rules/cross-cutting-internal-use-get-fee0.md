# Adopt Optional Cache Layer Pattern for Test File Code Block Retrieval: Internal Use Get

These rules are ALWAYS ACTIVE for all internal APIs within the mdtest crate that access parsed test artifacts from cached collections during test execution, diagnostic matching, and snapshot comparison phases.

### Rules

- **R-CACHE-001** MUST: Internal APIs MUST use .get() methods with indexed or keyed access when retrieving optional test artifacts from cached collections (code_blocks, files, directives).
- **R-CACHE-002** MUST: All HashMap, Vec, and collection access where the key or index may not exist MUST use .get() returning Option types.
- **R-CACHE-003** SHOULD: Prefer combinators like .and_then(), .map(), or .unwrap_or_default() over explicit match when appropriate for Option handling.
- **R-CACHE-004** MUST: For sequential access patterns like index + 1, validate bounds before calling .get() or handle None gracefully.
- **R-CACHE-005** SHOULD: Document which artifacts are guaranteed vs optional in struct field comments to guide API consumers.
- **R-CACHE-006** MUST: No direct indexing with [] operator on code_blocks, files, or directives collections without explicit justification and #[allow(clippy::unwrap_used)] annotation.

### Verify

```bash
# Count .get() usage on cache layer collections
grep -r '\.get(' crates/mdtest/src/ | grep -E '(code_blocks|files|directives)' | wc -l

# Verify no direct indexing on cache collections
grep -r '\[.*\]' crates/mdtest/src/ | grep -v '.get(' | grep -E '(code_blocks|files|directives)' || echo 'No direct indexing found'

# Run clippy with unwrap/expect lints enabled
cargo clippy --package mdtest -- -D clippy::unwrap_used -D clippy::expect_used
```

**Accept when:**
- All cache layer collection access uses .get() methods returning Option types
- No direct indexing with [] operator on code_blocks, files, or directives collections exists without documented justification
- Clippy passes with unwrap_used and expect_used lints enabled for mdtest crate
- Integration tests cover None cases for all .get() call sites
- Code review checklist confirms Option handling for cache layer access

<enforcement>
Claude Code MUST NOT skip or defer verification. All three verify commands MUST pass before accepting changes. Violations detected by clippy in CI MUST block merge. Runtime panics in test execution MUST be treated as P1 bugs.
</enforcement>