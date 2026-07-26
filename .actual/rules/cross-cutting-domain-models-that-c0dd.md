# Adopt Optional Cache Layer Pattern for Test File Code Block Retrieval: Domain Models That

These rules are ALWAYS ACTIVE for all domain models that cache parsed test structures, including code blocks, directives, file references, and regex captures in the mdtest crate.

### Rules

- **R-CACHE-001** MUST: Domain models that cache parsed test structures MUST use optional retrieval methods (.get()) that return Option types rather than panicking accessors.

### Verify

```bash
# Verify .get() usage on cached collections
grep -r '\.get(' crates/mdtest/src/ | grep -E '(code_blocks|directives|files|caps)\.get\(' | wc -l

# Verify no direct indexing on cached collections
! grep -r '\[.*\]' crates/mdtest/src/*.rs | grep -E '(code_blocks|directives|files)\[' || echo 'Found direct indexing'

# Verify no unwrap/expect usage
cargo clippy -- -W clippy::unwrap_used -W clippy::expect_used 2>&1 | grep -c 'warning:' || echo '0'
```

**Accept when:**
- All cache retrieval operations in mdtest modules use .get() methods returning Option types
- No direct indexing operations found on cached collections (code_blocks, directives, files)
- Clippy lints for unwrap_used and expect_used produce zero warnings in mdtest crate

<enforcement>
Claude Code MUST NOT skip or defer verification. CI pipeline fails if direct indexing is detected on cached collections. Clippy warnings for unwrap/expect usage are treated as errors. Code review blocks merge if optional retrieval patterns are not followed.
</enforcement>