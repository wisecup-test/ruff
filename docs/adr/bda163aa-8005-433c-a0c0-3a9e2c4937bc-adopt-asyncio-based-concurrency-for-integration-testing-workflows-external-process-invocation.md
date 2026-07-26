# Adopt Asyncio-Based Concurrency for Integration Testing Workflows: External Process Invocation

Status: proposed
Date: 2024-01-09
Deciders: Detection Pipeline (automated)

## Context

- Integration testing workflows require coordination of external subprocess execution, file system operations, and network I/O operations that benefit from concurrent execution patterns
- The codebase demonstrates consistent use of asyncio primitives (create_subprocess_exec, proc.communicate, async/await) across testing infrastructure in python/ruff-ecosystem/ruff_ecosystem/check.py, scripts/check_ecosystem.py, and scripts/ty_benchmark/src/benchmark/test_lsp_diagnostics.py
- Testing scenarios involve multiple independent operations such as cloning repositories, running linters, comparing results, and benchmarking LSP diagnostics that can execute concurrently
- The pattern emerged in ecosystem validation tools and benchmark suites where sequential execution would create unacceptable latency for CI/CD pipelines

## Problem Statement

Integration testing workflows that coordinate external processes, file operations, and network I/O require a concurrency model that prevents blocking operations from degrading test suite performance while maintaining deterministic test execution and clear error propagation paths.

## Decision

1. MUST: External process invocation in test workflows MUST use asyncio.create_subprocess_exec with PIPE-based stdout/stderr capture and await proc.communicate() for result collection

## Policy Block

- MUST External process invocation in test workflows MUST use asyncio.create_subprocess_exec with PIPE-based stdout/stderr capture and await proc.communicate() for result collection

In scope:
- Integration test modules that invoke external linters, compilers, or language servers
- Ecosystem validation scripts that clone repositories and execute tooling across multiple projects
- Benchmark suites that measure LSP diagnostics, incremental edits, or other interactive workflows
- Test orchestration functions that coordinate setup, execution, and teardown phases

Out of scope:
- Unit tests that operate purely on in-memory data structures without I/O
- Synchronous utility functions that perform pure computation or data transformation
- Test fixtures that execute once during session setup without concurrency requirements
- Legacy test modules not yet migrated to async patterns

Exceptions:
- EXC-001: External subprocess tools do not support concurrent execution due to file locking or resource contention
- EXC-002: Test framework or CI environment does not support asyncio event loop management

## Rationale

- Evidence from 3 files shows consistent adoption of asyncio primitives (create_subprocess_exec, proc.communicate, async coroutines) in integration testing contexts with 90.60% confidence
- The paradigm.concurrency_model facet demonstrates coordinated use of async functions (compare_check, ruff_check, clone, check, compare, initialize, setup, run, teardown) that enable parallel execution of independent test scenarios
- Integration testing workflows inherently involve I/O-bound operations (subprocess execution, file system access, network requests) where asyncio provides superior throughput compared to sequential execution without the complexity of thread management
- The pattern appears in ecosystem validation (check_ecosystem.py), linter comparison (check.py), and LSP benchmarking (test_lsp_diagnostics.py), indicating cross-cutting applicability across testing domains

## Consequences

Positive:
- Test suite execution time reduces significantly when multiple independent integration tests run concurrently rather than sequentially
- Asyncio event loop provides deterministic single-threaded execution model that simplifies debugging compared to thread-based concurrency
- Subprocess management through asyncio.create_subprocess_exec with PIPE capture enables non-blocking I/O and clean error propagation
- Pattern compatibility with pytest-asyncio enables gradual migration and coexistence with synchronous tests

Negative:
- Async/await syntax increases cognitive complexity for developers unfamiliar with coroutine-based programming models
- Debugging async code requires understanding of event loop mechanics and may complicate stack trace analysis
- Test framework integration requires pytest-asyncio or equivalent adapters, adding dependency overhead
- Mixed async/sync codebases create friction at boundaries where synchronous utilities must be wrapped or refactored

## Alternatives

- Use threading.Thread or concurrent.futures.ThreadPoolExecutor for parallel test execution (rejected)
  Rejected because: Thread-based concurrency introduces race conditions, requires explicit synchronization primitives, and provides no performance benefit for I/O-bound subprocess operations compared to asyncio
  When valid: When tests require true CPU parallelism for compute-intensive operations or when integrating with thread-only libraries
- Execute integration tests sequentially without concurrency primitives (rejected)
  Rejected because: Sequential execution creates unacceptable latency for ecosystem validation across multiple repositories and benchmark suites with dozens of test scenarios
  When valid: For small test suites with fewer than 5 integration tests or when debugging concurrency-related failures
- Use multiprocessing.Pool for process-level parallelism (rejected)
  Rejected because: Process-based parallelism incurs significant overhead for process creation and IPC, and complicates sharing of test fixtures and logging infrastructure
  When valid: When tests require true isolation of global state or when subprocess operations are CPU-bound rather than I/O-bound

## Risks

- Asyncio event loop conflicts with test framework lifecycle management or third-party libraries that assume synchronous execution
  Mitigation: Use pytest-asyncio with explicit event_loop_policy configuration and document compatibility requirements in test module docstrings
  Owner: Test infrastructure team
- Unhandled exceptions in concurrent coroutines may be silently suppressed or cause event loop corruption
  Mitigation: Wrap asyncio.gather calls with return_exceptions=False (default) to propagate failures and implement comprehensive logging in test orchestration functions
  Owner: Engineering team
- Resource exhaustion when spawning unbounded concurrent subprocesses against external services or file systems
  Mitigation: Implement asyncio.Semaphore-based rate limiting for subprocess execution and document concurrency limits in test configuration
  Owner: Test infrastructure team

## Implementation Notes

- Use pytest-asyncio plugin and mark async test functions with @pytest.mark.asyncio decorator to enable event loop integration
- Implement subprocess invocation with asyncio.create_subprocess_exec(executable, *args, stdout=PIPE, stderr=PIPE, cwd=path) and await proc.communicate() for result collection
- Structure test orchestration as async functions (async def clone, async def check, async def compare) that can be composed with asyncio.gather for parallel execution
- Combine asyncio with dataclasses for structured result objects and collections (set, dict) for diff tracking and result aggregation
- Configure logging with logging.getLogger(__name__) to ensure log messages from concurrent coroutines include proper context

## Continuation Context


Verify commands:
- grep -r 'async def.*test_' --include='test_*.py' --include='*_test.py' | wc -l
- grep -r 'asyncio.create_subprocess_exec' --include='*.py' scripts/ python/ | wc -l
- grep -r '@pytest.mark.asyncio' --include='test_*.py' --include='*_test.py' | wc -l
- python -m pytest --collect-only -q | grep -c 'test session starts'

Accept when:
- Integration test modules that invoke external processes use asyncio.create_subprocess_exec with async/await syntax
- Test orchestration functions (clone, check, compare, setup, run, teardown) are implemented as async coroutines
- Pytest configuration includes pytest-asyncio plugin and async tests execute successfully in CI pipeline

## Enforcement

- Verified by: Code review checklist requiring async/await patterns for new integration tests that invoke subprocesses
- Verified by: CI pipeline verification that pytest-asyncio is installed and async tests execute without event loop errors
- Verified by: Static analysis with grep or AST-based linting to detect synchronous subprocess.run calls in integration test modules
- Violation handling: Pull requests introducing synchronous subprocess calls in integration tests receive automated review comments requesting async refactoring
- Violation handling: Existing violations are tracked in technical debt backlog with priority based on test execution time impact
- Violation handling: Test suite performance regression triggers investigation of sequential execution patterns
- Exception process: Document exception rationale in test module docstring with reference to policy exception ID (EXC-001 or EXC-002)
- Exception process: Obtain approval from test infrastructure team lead or engineering manager as specified in policy exceptions
- Exception process: Create tracking issue for future migration if exception is temporary due to framework or tooling limitations