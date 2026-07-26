# Adopt Asyncio-Based Concurrency for Integration Testing Workflows: Async Test Functions

These rules are ALWAYS ACTIVE for integration test modules that invoke external linters, compilers, language servers, or coordinate ecosystem validation scripts and benchmark suites involving subprocess execution, file system operations, and network I/O.

### Rules

- **R-ASYNC-001** MUST: Async test functions MUST be compatible with pytest-asyncio or equivalent test framework adapters.
- **R-ASYNC-002** MUST: Integration test modules that invoke external processes MUST use asyncio.create_subprocess_exec with async/await syntax instead of synchronous subprocess.run calls.
- **R-ASYNC-003** MUST: Test orchestration functions (clone, check, compare, setup, run, teardown) that coordinate multiple independent operations MUST be implemented as async coroutines.
- **R-ASYNC-004** MUST: Async test functions MUST be marked with @pytest.mark.asyncio decorator to enable event loop integration.
- **R-ASYNC-005** MUST: Subprocess invocation MUST use asyncio.create_subprocess_exec(executable, *args, stdout=PIPE, stderr=PIPE, cwd=path) and await proc.communicate() for result collection.
- **R-ASYNC-006** MUST: Asyncio.gather calls MUST use return_exceptions=False (default) to propagate failures and enable comprehensive error handling.
- **R-ASYNC-007** SHOULD: Concurrent subprocess execution SHOULD be rate-limited using asyncio.Semaphore to prevent resource exhaustion against external services or file systems.
- **R-ASYNC-008** SHOULD: Test orchestration functions SHOULD be composed with asyncio.gather for parallel execution of independent test scenarios.
- **R-ASYNC-009** SHOULD: Logging in concurrent coroutines SHOULD use logging.getLogger(__name__) to ensure proper context in log messages.
- **R-ASYNC-010** MAY: Structured result objects MAY use dataclasses for result aggregation and collections (set, dict) for diff tracking.

### Verify

```bash
# Count async test functions in test modules
grep -r 'async def.*test_' --include='test_*.py' --include='*_test.py' | wc -l

# Count asyncio.create_subprocess_exec usage in scripts and tests
grep -r 'asyncio.create_subprocess_exec' --include='*.py' scripts/ python/ | wc -l

# Count @pytest.mark.asyncio decorators
grep -r '@pytest.mark.asyncio' --include='test_*.py' --include='*_test.py' | wc -l

# Verify pytest-asyncio is installed and async tests execute
python -m pytest --collect-only -q 2>/dev/null | grep -c 'test session starts' || echo 'pytest-asyncio not configured'

# Detect synchronous subprocess.run calls in integration test modules (violations)
grep -r 'subprocess\.run' --include='test_*.py' --include='*_test.py' scripts/ python/ | grep -v '#' | wc -l
```

**Accept when:**
- Integration test modules that invoke external processes use asyncio.create_subprocess_exec with async/await syntax
- Test orchestration functions (clone, check, compare, setup, run, teardown) are implemented as async coroutines
- Pytest configuration includes pytest-asyncio plugin and async tests execute successfully in CI pipeline
- All async test functions are decorated with @pytest.mark.asyncio
- Subprocess result collection uses await proc.communicate() pattern
- No synchronous subprocess.run calls exist in integration test modules

<enforcement>
Claude Code MUST NOT skip or defer verification. All rules in this file are mandatory for integration test code paths. Violations MUST be flagged during code review and tracked in technical debt backlog. Exceptions require documented rationale with reference to policy exception IDs (EXC-001 or EXC-002) and approval from test infrastructure team lead.
</enforcement>