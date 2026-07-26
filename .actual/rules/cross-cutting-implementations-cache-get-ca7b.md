# Use .get() Method Pattern for External Client Boundary Access: Implementations Cache Get

These rules are ALWAYS ACTIVE for all code in the mdtest crate that accesses external client data structures, including lib.rs, parser.rs, and matcher.rs modules.

### Rules

- **R-CACHE-001** MAY: Implementations MAY cache .get() results in local variables when the same boundary access is performed multiple times in a scope.

### Verify

```bash
# Count .get() usage on external collections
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
- .get() results are cached in local variables when accessed multiple times in the same scope
- None results from .get() calls are logged using tracing::error! with context

<enforcement>
Clause Code MUST NOT skip or defer verification. All external collection access patterns MUST be validated against the clippy::indexing_slicing lint before acceptance.
</enforcement>