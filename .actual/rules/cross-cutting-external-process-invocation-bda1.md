# Adopt Asyncio-Based Concurrency for Integration Testing Workflows: External Process Invocation

These rules are ALWAYS ACTIVE for integration test modules that invoke external linters, compilers, language servers, ecosystem validation scripts, and benchmark suites that coordinate subprocess execution, file operations, and network I/O.

### Rules

- **R-ASYNC-001** MUST: External process invocation in test workflows MUST use `asyncio.create_subprocess_exec` with PIPE-based stdout/stderr capture and `await proc.communicate()` for result collection.

### Verify

```bash
# Count async test functions
grep -r 'async def.*test_' --include='test_*.py' --include='*_test.py' | wc -l

# Count asyncio.create_subprocess_exec usage
grep -r 'asyncio.create_subprocess_exec' --include='*.py' scripts/ python/ | wc -l

# Count @pytest.mark.asyncio decorators
grep -r '@pytest.mark.asyncio' --include='test_*.py' --include='*_test.py' | wc -l

# Verify pytest-asyncio is installed and async tests execute
python -m pytest --collect-only -q 2>/dev/null | grep -c 'test session starts' || echo '0'
```

**Accept when:**
- Integration test modules that invoke external processes use `asyncio.create_subprocess_exec` with async/await syntax
- Test orchestration functions (clone, check, compare, setup, run, teardown) are implemented as async coroutines
- Pytest configuration includes pytest-asyncio plugin and async tests execute successfully in CI pipeline
- No synchronous `subprocess.run` calls exist in integration test modules

<enforcement>
Claude Code MUST NOT skip or defer verification of R-ASYNC-001. All integration test files invoking external processes MUST be reviewed for compliance with asyncio patterns. Violations MUST be flagged for refactoring or documented as exceptions (EXC-001 or EXC-002) with approval from test infrastructure team lead.
</enforcement>