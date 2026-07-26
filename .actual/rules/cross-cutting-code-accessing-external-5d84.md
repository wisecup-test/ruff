# Use .get() Method Pattern for External Client Boundary Access: Code Accessing External

These rules are ALWAYS ACTIVE for all code accessing external client collections in the mdtest crate, including test file code_blocks vectors, directive maps, suite files collections, token ranges, and regex capture groups.

### Rules

- **R-EX-001** MUST: Code accessing external client collections (test files, directives, parsed tokens) MUST use .get() methods that return Option types rather than direct indexing operations.
- **R-EX-002** MUST: Use .get() for all external collection access patterns: test_file.code_blocks.get(index), suite.files.get(file_index), directives.get(&key), and caps.get(0).
- **R-EX-003** MUST: Log None results from .get() calls using tracing::error! with context about what was being accessed and why.
- **R-EX-004** SHOULD: Chain .get() with .map() or match for immediate processing of Option results.
- **R-EX-005** SHOULD: Use if let Some(value) = collection.get(key) for simple conditional access patterns.

### Verify

```bash
# Count .get() usage on external collections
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
- None results from .get() calls are logged with tracing::error! or explicitly handled

<enforcement>
Claude Code MUST NOT skip or defer verification. All external collection access violations MUST be corrected before acceptance. CI build MUST pass clippy::indexing_slicing lint checks.
</enforcement>