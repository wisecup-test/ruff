# Standardize Test Function Naming with Async Framework Prefixes: Test Functions Validating

These rules are ALWAYS ACTIVE for test functions in linter resource directories (e.g., `resources/test/fixtures/`) that validate async framework behavior (trio, anyio) and web framework parameter patterns (fastapi).

### Rules

- **R-TEST-001** MUST: Test functions validating web framework parameter handling MUST include the parameter type or validation scenario in the function name using the pattern `test_{feature}_{parameter_type}`.
- **R-TEST-002** MUST: Test functions validating async framework behavior MUST include the framework identifier (trio, anyio, fastapi) in the function name as the first descriptive token after `test_`.
- **R-TEST-003** MUST: Async framework validation tests MUST be declared with `async def` to match the async execution model being validated; synchronous tests SHOULD use `def` even when testing async-related linting rules.
- **R-TEST-004** SHOULD: Test function names SHOULD follow snake_case convention with tokens ordered as `test_{framework}_{scenario}` or `test_{feature}_{parameter_type}`, prioritizing clarity over brevity.
- **R-TEST-005** SHOULD: When a test file validates multiple scenarios for a single linter rule, related test functions SHOULD be grouped together with consistent naming across the group (e.g., all ellipsis-related tests use `test_ellipsis_{type}` pattern).

### Verify

```bash
# Count test functions with framework identifiers in fixture directories
grep -r 'def test_' crates/ruff_linter/resources/test/fixtures/ | grep -E '(trio|anyio|fastapi)' | wc -l

# Find async test functions in fixture directories
find crates/ruff_linter/resources/test/fixtures/ -name '*.py' -exec grep -l 'async def test_' {} \;

# Identify test functions missing framework identifiers or descriptive tokens
grep -r 'def test_' crates/ruff_linter/resources/test/fixtures/ | grep -v -E '(trio|anyio|fastapi|ellipsis|simple)' | head -20
```

**Accept when:**
- Test functions in linter fixture directories include framework identifiers (trio, anyio, fastapi) or descriptive scenario tokens (ellipsis, simple) in their names.
- Async framework validation tests are declared with `async def` and include the framework name in the function identifier.
- Test function names follow snake_case convention with tokens ordered as `test_{framework}_{scenario}` or `test_{feature}_{parameter_type}`.
- New linter test fixtures follow the established naming pattern consistently across the test fixture library.

<enforcement>
Claude Code MUST NOT skip or defer verification of test function naming patterns in linter fixture directories. Pull requests with non-conformant test function names MUST receive automated or manual review comments identifying violations and suggesting corrected names.
</enforcement>