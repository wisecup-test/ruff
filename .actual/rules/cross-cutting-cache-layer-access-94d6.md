# Adopt Optional Cache Layer Pattern for Test File Code Block Retrieval: Cache Layer Access

These rules are ALWAYS ACTIVE for all internal APIs within the mdtest crate that access parsed test artifacts (code blocks, directives, file metadata) through collection types (HashMap, Vec, and other indexed structures).

### Rules

- **R-CACHE-001** MUST: Use `.get()` methods for all HashMap, Vec, and collection access where the key or index may not exist, returning Option types rather than panicking.
- **R-CACHE-002** MUST: Never use direct indexing with `[]` operator on `code_blocks`, `files`, or `directives` collections without explicit bounds validation and justification.
- **R-CACHE-003** SHOULD: Prefer Option combinators like `.and_then()`, `.map()`, or `.unwrap_or_default()` over explicit match expressions when appropriate for readability.
- **R-CACHE-004** SHOULD: Validate bounds before calling `.get()` on sequential access patterns (e.g., `index + 1`) or handle None gracefully with explicit error handling.
- **R-CACHE-005** MUST: Document which struct fields contain guaranteed vs optional artifacts in code comments to guide API consumers on expected access patterns.

### Verify

```bash
# Count cache layer collection access using .get() methods
grep -r '\.get(' crates/mdtest/src/ | grep -E '(code_blocks|files|directives)' | wc -l

# Verify no direct indexing on cache layer collections
grep -r '\[.*\]' crates/mdtest/src/ | grep -v '.get(' | grep -E '(code_blocks|files|directives)' || echo 'No direct indexing found'

# Run clippy with unwrap/expect lints enabled
cargo clippy --package mdtest -- -D clippy::unwrap_used -D clippy::expect_used
```

**Accept when:**
- All cache layer collection access uses `.get()` methods returning Option types
- No direct indexing with `[]` operator on `code_blocks`, `files`, or `directives` collections exists without documented justification
- Clippy passes with `unwrap_used` and `expect_used` lints enabled for mdtest crate
- Integration tests cover None cases for all `.get()` call sites
- Code review checklist confirms Option handling for cache layer access

<enforcement>
Claude Code MUST NOT skip or defer verification. All three verify commands MUST pass before accepting changes to cache layer access patterns. Runtime panics in test execution are treated as P1 bugs requiring immediate fix. Violations block CI builds and code review merges.
</enforcement>