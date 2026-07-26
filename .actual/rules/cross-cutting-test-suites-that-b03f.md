# Adopt Asyncio-Based Concurrency for Integration Testing Workflows: Test Suites That

These rules are ALWAYS ACTIVE for integration test modules that invoke external processes, file operations, and network I/O operations requiring concurrent execution patterns.

### Rules

- **R-ASYNC-001** SHOULD: Test suites that execute multiple independent validation scenarios SHOULD use asyncio.gather or similar primitives to parallelize execution.
- **R-ASYNC-002** MUST: Integration test modules that invoke external linters, compilers, or language servers MUST use asyncio.create_subprocess_exec with async/await syntax instead of synchronous subprocess.run calls.
- **R-ASYNC-003** SHOULD: Test orchestration functions (clone, check, compare, setup, run, teardown) SHOULD be implemented as async coroutines when coordinating multiple I/O-bound operations.
- **R-ASYNC-004** MUST: Async test functions MUST be marked with @pytest.mark.asyncio decorator to enable event loop integration.
- **R-ASYNC-005** SHOULD: Subprocess invocation SHOULD use asyncio.create_subprocess_exec(executable, *args, stdout=PIPE, stderr=PIPE, cwd=path) and await proc.communicate() for result collection.
- **R-ASYNC-006** SHOULD: Test orchestration SHOULD combine asyncio with dataclasses for structured result objects and collections (set, dict) for diff tracking and result aggregation.
- **R-ASYNC-007** SHOULD: Logging in concurrent coroutines SHOULD use logging.getLogger(__name__) to ensure log messages include proper context.
- **R-ASYNC-008** SHOULD: Resource exhaustion prevention SHOULD implement asyncio.Semaphore-based rate limiting for subprocess execution when spawning unbounded concurrent subprocesses.
- **R-ASYNC-009** MUST: Asyncio.gather calls MUST use return_exceptions=False (default) to propagate failures and enable comprehensive error handling.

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
grep -r 'subprocess\.run' --include='test_*.py' --include='*_test.py' scripts/ python/ | grep -v '#' | wc -l
```

**Accept when:**
- Integration test modules that invoke external processes use asyncio.create_subprocess_exec with async/await syntax
- Test orchestration functions (clone, check, compare, setup, run, teardown) are implemented as async coroutines
- Pytest configuration includes pytest-asyncio plugin and async tests execute successfully in CI pipeline
- No synchronous subprocess.run calls exist in integration test modules (count = 0)
- @pytest.mark.asyncio decorators are present on all async test functions

<enforcement>
Claude Code MUST NOT skip or defer verification. All integration test modules invoking external processes MUST conform to asyncio-based concurrency patterns. Violations MUST be flagged during code review with automated comments requesting async refactoring.
</enforcement>