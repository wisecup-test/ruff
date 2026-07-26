# Adopt Asyncio-Based Concurrency for Integration Testing Workflows: Test Utilities Combine

These rules are ALWAYS ACTIVE for integration test modules that invoke external linters, compilers, or language servers; ecosystem validation scripts that clone repositories and execute tooling across multiple projects; benchmark suites that measure LSP diagnostics, incremental edits, or other interactive workflows; and test orchestration functions that coordinate setup, execution, and teardown phases.

### Rules

- **R-ASYNC-001** MAY: Test utilities MAY combine asyncio with dataclasses for structured result aggregation and collections for diff tracking.
- **R-ASYNC-002** MUST: Integration test modules that invoke external processes use asyncio.create_subprocess_exec with async/await syntax.
- **R-ASYNC-003** MUST: Test orchestration functions (clone, check, compare, setup, run, teardown) be implemented as async coroutines.
- **R-ASYNC-004** MUST: Pytest configuration include pytest-asyncio plugin for async test execution.
- **R-ASYNC-005** SHOULD: Wrap asyncio.gather calls with return_exceptions=False (default) to propagate failures and implement comprehensive logging in test orchestration functions.
- **R-ASYNC-006** SHOULD: Implement asyncio.Semaphore-based rate limiting for subprocess execution to prevent resource exhaustion.
- **R-ASYNC-007** SHOULD: Mark async test functions with @pytest.mark.asyncio decorator to enable event loop integration.
- **R-ASYNC-008** SHOULD: Configure logging with logging.getLogger(__name__) to ensure log messages from concurrent coroutines include proper context.

### Verify

```bash
# Count async test functions
grep -r 'async def.*test_' --include='test_*.py' --include='*_test.py' | wc -l

# Count asyncio.create_subprocess_exec usage
grep -r 'asyncio.create_subprocess_exec' --include='*.py' scripts/ python/ | wc -l

# Count @pytest.mark.asyncio decorators
grep -r '@pytest.mark.asyncio' --include='test_*.py' --include='*_test.py' | wc -l

# Verify pytest-asyncio is installed and async tests execute
python -m pytest --collect-only -q 2>/dev/null | grep -c 'test session starts' || echo "0"

# Detect synchronous subprocess.run calls in integration test modules
grep -r 'subprocess\.run' --include='test_*.py' --include='*_test.py' --include='*_integration.py' | grep -v '#' | wc -l
```

**Accept when:**
- Integration test modules that invoke external processes use asyncio.create_subprocess_exec with async/await syntax
- Test orchestration functions (clone, check, compare, setup, run, teardown) are implemented as async coroutines
- Pytest configuration includes pytest-asyncio plugin and async tests execute successfully in CI pipeline
- No synchronous subprocess.run calls exist in integration test modules (or are documented as exceptions)
- Asyncio.Semaphore-based rate limiting is implemented for unbounded subprocess execution

<enforcement>
Claude Code MUST NOT skip or defer verification. All integration test modules invoking external processes MUST use asyncio patterns. Violations detected by static analysis MUST trigger automated review comments requesting async refactoring.
</enforcement>