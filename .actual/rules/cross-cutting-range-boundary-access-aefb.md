# Use .get() Method Pattern for External Client Boundary Access: Range Boundary Access

These rules are ALWAYS ACTIVE for all external collection access in the mdtest crate, particularly in lib.rs, parser.rs, and matcher.rs when accessing test file code_blocks, directive maps, suite files collections, token ranges, and regex capture groups.

### Rules

- **R-BOUNDARY-001** MUST: Range boundary access operations (start(), token_range()) MUST be preceded by safe collection access using .get() to prevent panics on invalid ranges.
- **R-BOUNDARY-002** MUST: All external collection access (test_file.code_blocks, suite.files, directives map lookups, regex caps) MUST use .get() instead of direct indexing.
- **R-BOUNDARY-003** MUST: None results from .get() calls MUST be logged using tracing::error! with context about what was being accessed and why.
- **R-BOUNDARY-004** SHOULD: Chain .get() with .map() or match for immediate processing of results (e.g., caps.get(0).map(|m| m.as_str())).
- **R-BOUNDARY-005** SHOULD: Use if let Some(value) = collection.get(key) for simple conditional access patterns.
- **R-BOUNDARY-006** MAY: Document exceptions to direct indexing with #[allow(clippy::indexing_slicing)] attribute and justification comment when indices are guaranteed valid by construction.

### Verify

```bash
# Count .get() usage on known external collections
grep -r '\.get(' crates/mdtest/src/ | grep -E '(code_blocks|directives|files|caps)' | wc -l

# Verify no direct indexing of external collections exists
grep -r '\[.*\]' crates/mdtest/src/*.rs | grep -v '.get(' | grep -E '(code_blocks|directives|files)' || echo 'No direct indexing found'

# Run clippy indexing_slicing lint
cargo clippy --package mdtest -- -W clippy::indexing_slicing
```

**Accept when:**
- All external collection access in lib.rs, parser.rs, and matcher.rs uses .get() methods
- No direct indexing operations (collection[index]) exist for external client data structures (code_blocks, directives, files, caps)
- Clippy indexing_slicing lint passes for the mdtest package
- None results from .get() calls are logged with tracing::error! and context

<enforcement>
Claude Code MUST NOT skip or defer verification. All external collection access violations MUST be caught by clippy::indexing_slicing lint in CI before merge.
</enforcement>