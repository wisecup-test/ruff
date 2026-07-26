# Use .get() Method for Safe Optional Cache Layer Access in Data Modeling: Data Access Code

These rules are ALWAYS ACTIVE for all data access code in the mdtest crate, particularly HashMap, BTreeMap, Vec, and slice indexing operations where the key or index may be absent.

### Rules

- **R-DATA-001** MUST NOT: Data access code MUST NOT use unwrap(), expect(), or direct indexing on collections where the key or index may be absent.
- **R-DATA-002** MUST: Replace HashMap/BTreeMap indexing (map[key]) with map.get(&key) and handle the Option<&V> result.
- **R-DATA-003** MUST: Replace Vec/slice indexing (vec[idx]) with vec.get(idx) when index bounds are not guaranteed.
- **R-DATA-004** SHOULD: Use pattern matching (if let Some(value) = collection.get(key)) for simple presence checks.
- **R-DATA-005** SHOULD: Use Option combinators (.map(), .and_then(), .unwrap_or()) for transformations and defaults.
- **R-DATA-006** SHOULD: Prefer early returns with if-let or match for complex logic; reserve combinators for simple transformations.
- **R-DATA-007** MAY: Document invariants with inline comments when direct indexing is safe (e.g., 'index guaranteed by prior bounds check').

### Verify

```bash
# Count direct indexing operations not using .get() or marked as safe
grep -r '\[.*\]' crates/mdtest/src/*.rs | grep -v '.get(' | grep -v '// safe:' | wc -l

# Run clippy indexing_slicing lint
cargo clippy -- -W clippy::indexing_slicing 2>&1 | grep 'crates/mdtest' | wc -l

# Count .get() usage in mdtest modules
rg '\.get\(' crates/mdtest/src/ | wc -l
```

**Accept when:**
- All HashMap, BTreeMap, and Vec access in mdtest modules uses .get() method unless documented as safe with inline comments
- Clippy indexing_slicing lint produces zero warnings for mdtest crate
- Direct indexing grep command returns 0 results (excluding documented safe cases)
- Code review checklist includes verification of safe collection access patterns

<enforcement>
Clippy lint clippy::indexing_slicing MUST be enabled in CI pipeline with deny warnings. Code review MUST block merge until direct indexing is replaced with .get() or documented as safe with invariant justification. Claude Code MUST NOT skip verification of these rules.
</enforcement>