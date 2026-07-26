# Adopt .get() Pattern for External Client Boundary Access in Testing Infrastructure: Regex Capture Group

These rules are ALWAYS ACTIVE for all files in `crates/mdtest/src/` that access parsed test file data structures, collection access patterns for code_blocks, directives, files, and suite data, regex capture group access in matcher.rs, and any boundary crossing between test runner and external test data.

### Rules

- **R-BOUNDARY-001** MUST: Use `.get()` method for all collection access on external client data structures (code_blocks, directives, files, suite data) rather than direct indexing.
- **R-BOUNDARY-002** MUST: Handle the returned `Option` type explicitly using pattern matching (`if let Some(value)`, `match`, or combinators like `and_then`/`map`) rather than calling `.unwrap()` or `.expect()`.
- **R-BOUNDARY-003** SHOULD: Regex capture group access (`caps.get(0)`) SHOULD follow the same Option-returning pattern for consistency with other collection access.
- **R-BOUNDARY-004** SHOULD: When `.get()` returns `None`, log the missing key/index and file context before returning an error to aid debugging.
- **R-BOUNDARY-005** MAY: Cache `.get()` results in local variables when the same element is accessed multiple times to avoid repeated bounds checking.

### Verify

```bash
# Check for direct indexing on external client data (excluding comments, vec!, and array literals)
grep -r '\[.*\]' crates/mdtest/src/*.rs | grep -v '.get(' | grep -v '// ' | grep -v 'vec!\[' | grep -v 'array\[' || echo 'No direct indexing found'

# Count .get() usage across the crate
rg '\.get\(' crates/mdtest/src/ --count

# Enforce clippy lints against unwrap_used and expect_used
cargo clippy --package mdtest -- -D clippy::unwrap_used -D clippy::expect_used
```

**Accept when:**
- All collection access in `crates/mdtest/src/` uses `.get()` methods with explicit Option handling
- No direct indexing operations (`collection[index]`) exist on external client data structures
- Clippy lints for `unwrap_used` and `expect_used` pass without violations in the mdtest crate
- Regex capture group access in matcher.rs uses `.get()` with explicit Option handling

<enforcement>
Claude Code MUST NOT skip or defer verification. All three verify commands MUST pass before accepting changes to mdtest collection access patterns.
</enforcement>