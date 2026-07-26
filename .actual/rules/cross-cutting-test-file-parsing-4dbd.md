# Adopt .get() Pattern for External Client Boundary Access in Testing Infrastructure: Test File Parsing

These rules are ALWAYS ACTIVE for all code in `crates/mdtest/src/` that accesses parsed test file data structures, including collection access patterns for code_blocks, directives, files, suite data, and regex capture groups at external client boundaries.

### Rules

- **R-MDTEST-001** MUST: Test file parsing code MUST handle None results from .get() operations explicitly, distinguishing between missing data and validation failures.

### Verify

```bash
# Check for direct indexing on external client data structures
grep -r '\[.*\]' crates/mdtest/src/*.rs | grep -v '.get(' | grep -v '// ' | grep -v 'vec!\[' | grep -v 'array\[' || echo 'No direct indexing found'

# Count .get() usage across the crate
rg '\.get\(' crates/mdtest/src/ --count

# Enforce clippy lints against unwrap/expect in mdtest crate
cargo clippy --package mdtest -- -D clippy::unwrap_used -D clippy::expect_used
```

**Accept when:**
- All collection access in `crates/mdtest/src/` uses .get() methods with explicit Option handling
- No direct indexing operations (collection[index]) exist on external client data structures
- Clippy lints for unwrap_used and expect_used pass without violations in the mdtest crate
- Regex capture group access in matcher.rs uses .get() for safe boundary handling

<enforcement>
Claude Code MUST NOT skip or defer verification. All three verify commands MUST pass before accepting changes to test file parsing code. Violations detected by clippy lints or grep patterns MUST be refactored or documented with explicit #[allow(...)] annotations approved by two reviewers.
</enforcement>