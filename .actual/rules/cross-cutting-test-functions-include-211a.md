# Standardize Test Function Naming with Async Framework Prefixes: Test Functions Include

These rules are ALWAYS ACTIVE for test functions in linter resource directories (e.g., `resources/test/fixtures/`) that validate async framework behavior (trio, anyio) and web framework parameter patterns (fastapi).

### Rules

- **R-TEST-NAMING-001** MUST: Test functions validating async framework behavior or web framework parameter patterns include framework identifiers (trio, anyio, fastapi) or descriptive scenario tokens (ellipsis, simple) in their names.
- **R-TEST-NAMING-002** MUST: Async framework validation tests are declared with `async def` and include the framework name in the function identifier.
- **R-TEST-NAMING-003** MUST: Test function names follow snake_case convention with tokens ordered as `test_{framework}_{scenario}` or `test_{feature}_{parameter_type}`.
- **R-TEST-NAMING-004** MAY: Test functions MAY include additional descriptive suffixes (e.g., '_helpers') to distinguish helper validation tests from primary behavior tests.

### Verify

```bash
# Count test functions with framework identifiers in linter fixture directories
grep -r 'def test_' crates/ruff_linter/resources/test/fixtures/ | grep -E '(trio|anyio|fastapi)' | wc -l

# Find async test functions in fixture directories
find crates/ruff_linter/resources/test/fixtures/ -name '*.py' -exec grep -l 'async def test_' {} \;

# Identify test functions missing framework identifiers (potential violations)
grep -r 'def test_' crates/ruff_linter/resources/test/fixtures/ | grep -v -E '(trio|anyio|fastapi|ellipsis|simple)' | head -20
```

**Accept when:**
- Test functions in linter fixture directories include framework identifiers (trio, anyio, fastapi) or descriptive scenario tokens (ellipsis, simple) in their names.
- Async framework validation tests are declared with `async def` and include the framework name in the function identifier.
- Test function names follow snake_case convention with tokens ordered as `test_{framework}_{scenario}` or `test_{feature}_{parameter_type}`.
- Test files are named after linter rule identifiers (ASYNC115.py, ASYNC116.py, FAST002_2.py) with corresponding test function naming patterns.

<enforcement>
Claude Code MUST NOT skip or defer verification of test function naming patterns in linter fixture directories. All new test functions must conform to the naming convention before acceptance.
</enforcement>