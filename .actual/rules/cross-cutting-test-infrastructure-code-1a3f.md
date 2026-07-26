# Adopt .get() Pattern for External Client Boundary Access in Testing Infrastructure: Test Infrastructure Code

These rules are ALWAYS ACTIVE for all code in `crates/mdtest/src/` that accesses parsed test file data structures, including collection access patterns for code_blocks, directives, files, suite data, regex capture groups, and any boundary crossing between test runner and external test data.

### Rules

- **R-MDTEST-001** MUST NOT: Test infrastructure code MUST NOT use panic-inducing direct index access (e.g., `collection[index]`) on external client data structures. All collection access at external boundaries MUST use `.get()` with explicit `Option` handling.

### Verify

```bash
# Check for direct indexing patterns on external client data
grep -r '\[.*\]' crates/mdtest/src/*.rs | grep -v '.get(' | grep -v '// ' | grep -v 'vec!\[' | grep -v 'array\[' || echo 'No direct indexing found'

# Count .get() usage to verify pattern adoption
rg '\.get\(' crates/mdtest/src/ --count

# Enforce clippy lints against unwrap/expect in mdtest crate
cargo clippy --package mdtest -- -D clippy::unwrap_used -D clippy::expect_used
```

**Accept when:**
- All collection access in `crates/mdtest/src/` uses `.get()` methods with explicit `Option` handling
- No direct indexing operations (`collection[index]`) exist on external client data structures
- Clippy lints for `unwrap_used` and `expect_used` pass without violations in the mdtest crate
- Any exceptions are documented with `#[allow(clippy::unwrap_used)]` comments explaining why direct access is safe

<enforcement>
Claude Code MUST NOT skip or defer verification. All collection access patterns in test infrastructure code must be validated against these rules before acceptance.
</enforcement>