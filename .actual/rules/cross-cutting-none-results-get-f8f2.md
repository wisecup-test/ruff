# Use .get() Method Pattern for External Client Boundary Access: None Results Get

These rules are ALWAYS ACTIVE for all external collection access in the mdtest crate, particularly in lib.rs, parser.rs, and matcher.rs when accessing test file code_blocks, directive maps, suite files collections, token ranges, and regex capture groups.

### Rules

- **R-GET-001** MUST: Use .get() method for all external collection access (test_file.code_blocks.get(index), suite.files.get(file_index), directives.get(&key)) instead of direct indexing operations.
- **R-GET-002** SHOULD: Log None results from .get() operations using tracing::error! to maintain observability of boundary access failures.
- **R-GET-003** SHOULD: Chain .get() with .map() or match for immediate processing of Option results (e.g., caps.get(0).map(|m| m.as_str())).
- **R-GET-004** SHOULD: Use if let Some(value) = collection.get(key) for simple conditional access patterns.
- **R-GET-005** MAY: Document exception rationale in code comments explaining why direct indexing is safe, with #[allow(clippy::indexing_slicing)] attribute when exceptions are necessary.

### Verify

```bash
# Count .get() usage on known external collections
grep -r '\.get(' crates/mdtest/src/ | grep -E '(code_blocks|directives|files|caps)' | wc -l

# Verify no direct indexing exists for external collections
grep -r '\[.*\]' crates/mdtest/src/*.rs | grep -v '.get(' | grep -E '(code_blocks|directives|files)' || echo 'No direct indexing found'

# Run clippy indexing_slicing lint
cargo clippy --package mdtest -- -W clippy::indexing_slicing
```

**Accept when:**
- All external collection access in lib.rs, parser.rs, and matcher.rs uses .get() methods
- No direct indexing operations (collection[index]) exist for external client data structures (code_blocks, directives, files, caps)
- Clippy indexing_slicing lint passes for the mdtest package
- None results from .get() are logged with tracing::error! or explicitly handled

<enforcement>
Claude Code MUST NOT skip or defer verification. All external collection access violations MUST be caught by clippy::indexing_slicing lint in CI before merge. Code review MUST verify .get() usage for external collections and presence of tracing logs for None cases.
</enforcement>