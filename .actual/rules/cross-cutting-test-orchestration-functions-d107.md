# Adopt Asyncio-Based Concurrency for Integration Testing Workflows: Test Orchestration Functions

These rules are ALWAYS ACTIVE for integration test modules that invoke external linters, compilers, language servers, or coordinate ecosystem validation scripts and benchmark suites involving subprocess execution, file system operations, and network I/O.

### Rules

- **R-ASYNC-001** SHOULD: Test orchestration functions (clone, check, compare, initialize, setup, run, teardown) SHOULD be implemented as async coroutines to enable concurrent execution of independent test scenarios.

- **R-ASYNC-002** SHOULD: Use `asyncio.create_subprocess_exec(executable, *args, stdout=PIPE, stderr=PIPE, cwd=path)` with `await proc.communicate()` for non-blocking subprocess invocation in integration tests.

- **R-ASYNC-003** SHOULD: Structure test orchestration as composable async functions that can be executed concurrently with `asyncio.gather()` for parallel execution of independent operations.

- **R-ASYNC-004** SHOULD: Mark async test functions with `@pytest.mark.asyncio` decorator to enable pytest-asyncio event loop integration.

- **R-ASYNC-005** SHOULD: Implement `asyncio.Semaphore`-based rate limiting for subprocess execution to prevent resource exhaustion when spawning concurrent subprocesses.

- **R-ASYNC-006** SHOULD: Use `asyncio.gather()` with `return_exceptions=False` (default) to propagate failures from concurrent coroutines and implement comprehensive logging in test orchestration functions.

- **R-ASYNC-007** SHOULD: Combine asyncio with dataclasses for structured result objects and collections (set, dict) for diff tracking and result aggregation across concurrent test operations.

- **R-ASYNC-008** SHOULD: Configure logging with `logging.getLogger(__name__)` to ensure log messages from concurrent coroutines include proper context and traceability.

### Verify

```bash
# Count async test functions in integration test modules
grep -r 'async def.*test_' --include='test_*.py' --include='*_test.py' | wc -l

# Count asyncio.create_subprocess_exec invocations in scripts and test code
grep -r 'asyncio.create_subprocess_exec' --include='*.py' scripts/ python/ | wc -l

# Count @pytest.mark.asyncio decorated tests
grep -r '@pytest.mark.asyncio' --include='test_*.py' --include='*_test.py' | wc -l

# Verify pytest-asyncio plugin is installed and async tests execute
python -m pytest --collect-only -q 2>/dev/null | grep -c 'asyncio' || echo "0"

# Detect synchronous subprocess.run calls in integration test modules (violations)
grep -r 'subprocess\.run' --include='test_*.py' --include='*_test.py' --include='*_integration.py' | grep -v '#' | wc -l
```

**Accept when:**
- Integration test modules that invoke external processes use `asyncio.create_subprocess_exec` with async/await syntax
- Test orchestration functions (clone, check, compare, setup, run, teardown) are implemented as async coroutines
- Pytest configuration includes pytest-asyncio plugin and async tests execute successfully in CI pipeline
- Concurrent subprocess execution demonstrates measurable reduction in test suite execution time compared to sequential execution
- No unhandled exceptions occur in concurrent coroutines; failures propagate cleanly through `asyncio.gather()`

<enforcement>
Clause Code MUST NOT skip or defer verification of async/await patterns in integration test modules. Violations (synchronous subprocess.run calls in integration tests) MUST be flagged for refactoring. Resource exhaustion risks MUST be mitigated with Semaphore-based rate limiting.
</enforcement>