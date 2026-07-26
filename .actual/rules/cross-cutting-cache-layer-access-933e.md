# Use Cache-Layer Pattern for Indexed Access to Parsed Test Structures: Cache Layer Access

These rules are ALWAYS ACTIVE for all access to parsed test structures (code_blocks, directives, suite.files collections) in the mdtest crate during test execution and snapshot validation.

### Rules

- **R-CACHE-001** SHOULD: Cache layer access patterns SHOULD be used for collections that are parsed once and accessed multiple times during test execution.
- **R-CACHE-002** MUST: Replace all instances of `collection[index]` with `collection.get(index)` for test_file.code_blocks, section.directives, and suite.files.
- **R-CACHE-003** MUST: Use pattern matching or `?` operator for error propagation when None indicates a failure condition.
- **R-CACHE-004** SHOULD: Use `unwrap_or`, `unwrap_or_else`, or `unwrap_or_default` only when None represents a valid state with a sensible default.
- **R-CACHE-005** SHOULD: Add `tracing::warn!` or `tracing::error!` calls when None is unexpected to aid debugging of parser issues.
- **R-CACHE-006** MUST NOT: Use direct indexing on test structure collections without explicit bounds guarantee comments.
- **R-CACHE-007** MUST NOT: Call `unwrap()` or `expect()` on `.get()` results without justifying comments.

### Verify

```bash
# Check for direct indexing patterns on code_blocks
grep -r '\.code_blocks\[' crates/mdtest/src/ && echo 'Found direct indexing on code_blocks' || echo 'No direct indexing on code_blocks found'

# Check for direct indexing patterns on directives
grep -r '\.directives\[' crates/mdtest/src/ && echo 'Found direct indexing on directives' || echo 'No direct indexing on directives found'

# Check for direct indexing patterns on suite.files
grep -r '\.files\[' crates/mdtest/src/ && echo 'Found direct indexing on files' || echo 'No direct indexing on files found'

# Count .get() method usage for safe access patterns
rg '\.get\([^)]+\)' crates/mdtest/src/ | wc -l

# Verify no unwrap() on .get() results without comments
grep -r '\.get([^)]*)\.unwrap()' crates/mdtest/src/ | grep -v '// ' && echo 'Found unwrap without justification' || echo 'All unwrap calls are justified'
```

**Accept when:**
- All access to code_blocks, directives, and suite.files collections uses `.get()` methods returning Option
- No `unwrap()` or `expect()` calls on `.get()` results without justifying comments
- Grep commands for direct indexing patterns (`[index]`) return no matches in mdtest source files
- `.get()` results are handled via pattern matching, `?` operator, or explicit error logging
- When `unwrap_or*` is used, it is only for cases where None represents a valid state with a sensible default

<enforcement>
Clause Code MUST NOT skip or defer verification. All three grep commands must return no matches (or only matches with justifying comments) before code is accepted. The `.get()` usage count must be non-zero and consistent with the scope of parsed test structures.
</enforcement>