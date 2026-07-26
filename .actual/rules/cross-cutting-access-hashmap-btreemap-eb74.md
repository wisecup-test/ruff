# Use .get() Method for Safe Optional Cache Layer Access in Data Modeling: Access Hashmap Btreemap

These rules are ALWAYS ACTIVE for all HashMap, BTreeMap, Vec, and slice access operations in mdtest modules where bounds or key presence are not statically guaranteed.

### Rules

- **R-SAFE-001** MUST: All access to HashMap, BTreeMap, or similar key-value collections MUST use the .get() method rather than direct indexing to return Option<&V>.
- **R-SAFE-002** MUST: Vec and slice indexing operations where bounds are not statically guaranteed MUST use .get(idx) instead of direct indexing.
- **R-SAFE-003** MUST: Directive lookups (self.section.directives.get, self.directives.get) MUST use .get() method.
- **R-SAFE-004** MUST: File and code block retrieval (self.suite.files.get, test_file.code_blocks.get) MUST use .get() method.
- **R-SAFE-005** MUST: Regex capture group access (caps.get) MUST use .get() method.
- **R-SAFE-006** SHOULD: Prefer early returns with if-let or match for complex Option handling logic rather than deeply nested combinators.
- **R-SAFE-007** MAY: Direct indexing is permitted only with compile-time constant indices or immediately following insertion where presence is guaranteed, and MUST be documented with inline comment (// safe: reason).

### Verify

```bash
# Count direct indexing operations not using .get() and not marked safe
grep -r '\[.*\]' crates/mdtest/src/*.rs | grep -v '.get(' | grep -v '// safe:' | wc -l

# Run clippy indexing_slicing lint
cargo clippy -- -W clippy::indexing_slicing 2>&1 | grep 'crates/mdtest' | wc -l

# Count .get() usage across mdtest modules
rg '\.get\(' crates/mdtest/src/ | wc -l
```

**Accept when:**
- All HashMap, BTreeMap, and Vec access in mdtest modules uses .get() method unless documented as safe with inline comment
- Clippy indexing_slicing lint produces zero warnings for mdtest crate
- Code review checklist includes verification of safe collection access patterns
- Direct indexing grep command returns 0 results (excluding documented safe cases)

<enforcement>
Clause Code MUST NOT skip or defer verification. All collection access must be validated against R-SAFE-001 through R-SAFE-007 before code review approval. CI pipeline MUST fail on clippy::indexing_slicing warnings.
</enforcement>