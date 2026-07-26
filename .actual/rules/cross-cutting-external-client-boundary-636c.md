# Use .get() Method Pattern for External Client Boundary Access: External Client Boundary

These rules are ALWAYS ACTIVE for all external collection access patterns in the mdtest crate, particularly in lib.rs, parser.rs, and matcher.rs modules where test files, directives, and diagnostic data structures are accessed.

### Rules

- **R-EXT-001** MUST: Use .get() method for all external client boundary collection access (test_file.code_blocks.get(index), suite.files.get(file_index), directives.get(&key)).
- **R-EXT-002** MUST: Never use direct indexing operations (collection[index]) for external client data structures that may contain missing keys or out-of-bounds indices.
- **R-EXT-003** SHOULD: Chain .get() with .map() or match for immediate processing of Option results (e.g., caps.get(0).map(|m| m.as_str())).
- **R-EXT-004** SHOULD: Log None results using tracing::error! with context about what was being accessed and why.
- **R-EXT-005** SHOULD: Use if let Some(value) = collection.get(key) for simple conditional access patterns.
- **R-EXT-006** MAY: Document exception rationale in code comments when direct indexing is provably safe, with #[allow(clippy::indexing_slicing)] attribute and two-maintainer approval.

### Verify

```bash
# Count .get() usage on external collections
grep -r '\.get(' crates/mdtest/src/ | grep -E '(code_blocks|directives|files|caps)' | wc -l

# Verify no direct indexing on external collections
grep -r '\[.*\]' crates/mdtest/src/*.rs | grep -v '.get(' | grep -E '(code_blocks|directives|files)' || echo 'No direct indexing found'

# Run clippy indexing_slicing lint
cargo clippy --package mdtest -- -W clippy::indexing_slicing
```

**Accept when:**
- All external collection access in lib.rs, parser.rs, and matcher.rs uses .get() methods
- No direct indexing operations (collection[index]) exist for external client data structures (code_blocks, directives, files, caps)
- Clippy indexing_slicing lint passes for the mdtest package with no violations
- None results from .get() calls are either handled explicitly or logged with tracing::error!

<enforcement>
Clause Code MUST NOT skip or defer verification. All external collection access patterns MUST be verified against the clippy::indexing_slicing lint before merge. Violations block CI builds and code review approval.
</enforcement>