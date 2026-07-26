# Adopt .get() Pattern for External Client Boundary Access in Testing Infrastructure: Collection Access Patterns

These rules are ALWAYS ACTIVE for all code in `crates/mdtest/src/` that accesses parsed test file data structures, including collection access patterns for code_blocks, directives, files, suite data, and regex capture groups at external client boundaries.

### Rules

- **R-COLL-001** SHOULD: Collection access patterns SHOULD be consistent across all test infrastructure modules (lib.rs, parser.rs, matcher.rs).
- **R-COLL-002** MUST: Use `.get()` method for all collection access on external client data structures (code_blocks, directives, files, suite data) rather than direct indexing.
- **R-COLL-003** MUST: Handle Option types explicitly using pattern matching (`if let Some(value)`) or combinators (`and_then`, `map`) rather than `.unwrap()` or `.expect()`.
- **R-COLL-004** MUST: Apply `.get()` pattern to regex capture groups (e.g., `caps.get(0)`) to handle malformed input gracefully.
- **R-COLL-005** SHOULD: Cache `.get()` results in local variables when the same element is accessed multiple times to avoid repeated bounds checking.
- **R-COLL-006** SHOULD: Log missing keys/indices with file context before returning an error to aid debugging.

### Verify

```bash
# Check for direct indexing on collections (excluding safe patterns)
grep -r '\[.*\]' crates/mdtest/src/*.rs | grep -v '.get(' | grep -v '// ' | grep -v 'vec!\[' | grep -v 'array\[' || echo 'No direct indexing found'

# Count .get() usage across the crate
rg '\.get\(' crates/mdtest/src/ --count

# Enforce clippy lints against unwrap/expect in mdtest
cargo clippy --package mdtest -- -D clippy::unwrap_used -D clippy::expect_used
```

**Accept when:**
- All collection access in `crates/mdtest/src/` uses `.get()` methods with explicit Option handling
- No direct indexing operations (`collection[index]`) exist on external client data structures
- Clippy lints for `unwrap_used` and `expect_used` pass without violations in the mdtest crate
- Regex capture group access uses `.get()` pattern consistently

<enforcement>
Claude Code MUST NOT skip or defer verification. All three verify commands MUST pass before accepting changes to collection access patterns in the mdtest crate. Code review MUST check for Option handling patterns and flag any `.unwrap()` or `.expect()` calls on external client data as violations unless explicitly justified with `#[allow(clippy::unwrap_used)]` comments approved by two reviewers.
</enforcement>