# Adopt Asyncio-Based Concurrency for Integration Testing Workflows: Integration Test Functions

These rules are ALWAYS ACTIVE for integration test modules that invoke external processes, perform file I/O operations, or coordinate network requests.

### Rules

- **R-ASYNC-001** MUST: Integration test functions that coordinate subprocess execution, file I/O, or network operations MUST use asyncio coroutines with async/await syntax.

### Verify

```bash
# Count async test functions
grep -r 'async def.*test_' --include='test_*.py' --include='*_test.py' | wc -l

# Count asyncio.create_subprocess_exec usage in scripts and tests
grep -r 'asyncio.create_subprocess_exec' --include='*.py' scripts/ python/ | wc -l

# Count pytest.mark.asyncio decorators
grep -r '@pytest.mark.asyncio' --include='test_*.py' --include='*_test.py' | wc -l

# Verify pytest-asyncio is installed and async tests execute
python -m pytest --collect-only -q 2>/dev/null | grep -c 'test session starts' || echo "0"
```

**Accept when:**
- Integration test modules that invoke external processes use asyncio.create_subprocess_exec with async/await syntax
- Test orchestration functions (clone, check, compare, setup, run, teardown) are implemented as async coroutines
- Pytest configuration includes pytest-asyncio plugin and async tests execute successfully in CI pipeline
- No synchronous subprocess.run calls exist in integration test modules

<enforcement>
Clause Code MUST NOT skip or defer verification. All integration test functions coordinating subprocess execution, file I/O, or network operations MUST be refactored to use asyncio/await patterns. Violations must be tracked and remediated according to the exception process documented in the ADR.
</enforcement>