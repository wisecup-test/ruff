# Standardize Test Framework Function Naming with test_ Prefix: Test Fixture Files

These rules are ALWAYS ACTIVE for all test functions in designated test directories (e.g., resources/test/fixtures/, tests/) across multiple testing frameworks including pytest, fastapi, airflow, trio, and anyio.

### Rules

- **R-TEST-001** MUST: Test fixture files containing test functions MUST be placed in designated test directories (e.g., resources/test/fixtures/, tests/).
- **R-TEST-002** MUST: All test functions intended for automated test discovery MUST use the test_ prefix in their function name (def test_* or async def test_*).
- **R-TEST-003** MUST: Helper functions within test modules MUST use non-test naming patterns (underscore prefix or clear helper names) to avoid accidental discovery.
- **R-TEST-004** SHOULD: Test module docstrings SHOULD document framework-specific decorators (@pytest.fixture, @task, @app.get) and their relationship to test execution.
- **R-TEST-005** MAY: Framework-specific fixture functions decorated with @pytest.fixture or similar decorators that provide test dependencies rather than execute tests MAY be exempted from the test_ prefix requirement when explicitly documented.
- **R-TEST-006** MAY: Helper functions within test modules that are called by test functions but do not themselves constitute independent test cases MAY be exempted from the test_ prefix requirement when explicitly documented.

### Verify

```bash
# Count test functions with test_ prefix
grep -r 'def test_' tests/ resources/test/fixtures/ | wc -l

# Count async test functions with test_ prefix
grep -r 'async def test_' tests/ resources/test/fixtures/ | wc -l

# Find test files without any test_ functions (excluding __init__.py)
find tests/ resources/test/fixtures/ -name '*.py' -exec grep -L 'def test_\|async def test_' {} \; | grep -v __init__.py
```

**Accept when:**
- All test functions intended for automated discovery use the test_ prefix in their function name
- Test discovery tools successfully identify and execute all test cases without manual configuration
- Helper functions within test modules use non-test naming patterns (underscore prefix or clear helper names) to avoid accidental discovery
- Framework-specific fixture functions and helper functions are explicitly documented in test module docstrings explaining their exemption from naming conventions

<enforcement>
Claude Code MUST NOT skip or defer verification. All test functions in designated test directories MUST comply with the test_ prefix naming convention or be explicitly documented as exceptions with test lead approval.
</enforcement>