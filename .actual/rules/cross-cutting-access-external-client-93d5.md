# Adopt .get() Pattern for External Client Boundary Access in Testing Infrastructure: Access External Client

These rules are ALWAYS ACTIVE for all files in `crates/mdtest/src/` that access parsed test file data structures and external client collections.

### Rules

- **R-EX-001** MUST: All access to external client data collections (code_blocks, directives, files) MUST use .get() methods that return Option types rather than direct indexing.
- **R-EX-002** MUST: Use pattern matching (if let Some(value) = collection.get(key)) for single access with immediate handling.
- **R-EX-003** SHOULD: For chained access, prefer the ? operator with Option or use and_then/map combinators to avoid nested matches.
- **R-EX-004** MUST: When .get() returns None, log the missing key/index and file context before returning an error to aid debugging.
- **R-EX-005** MUST: Apply the same .get() pattern to regex capture groups (caps.get(0)) to handle malformed input gracefully.
- **R-EX-006** MUST NOT: Use .unwrap() or .expect() after .get() calls on external client data, as this reintroduces panic risk.

### Verify

```bash
# Check for direct indexing on external client collections
grep -r '\[.*\]' crates/mdtest/src/*.rs | grep -v '.get(' | grep -v '// ' | grep -v 'vec!\[' | grep -v 'array\[' || echo 'No direct indexing found'

# Count .get() usage across the crate
rg '\.get\(' crates/mdtest/src/ --count

# Enforce clippy lints against unwrap/expect in mdtest crate
cargo clippy --package mdtest -- -D clippy::unwrap_used -D clippy::expect_used
```

**Accept when:**
- All collection access in crates/mdtest/src/ uses .get() methods with explicit Option handling
- No direct indexing operations (collection[index]) exist on external client data structures
- Clippy lints for unwrap_used and expect_used pass without violations in the mdtest crate
- Regex capture group access uses .get() instead of direct indexing
- Error messages include context (file, line, expected element type) when .get() returns None

<enforcement>
Claude Code MUST NOT skip or defer verification. All collection access patterns must be validated against the verify commands before accepting changes to crates/mdtest/src/.
</enforcement>