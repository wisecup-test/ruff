# Standardize Integration Testing Patterns for External API Interactions: Integration Tests Task

These rules are ALWAYS ACTIVE for integration tests in FastAPI route handlers, Airflow task definitions, and HTTP client interactions within test fixtures.

### Rules

- **R-INT-001** SHOULD: Integration tests for task orchestration frameworks (e.g., Airflow) SHOULD validate variable retrieval and task decorator behavior within DAG execution contexts.
- **R-INT-002** SHOULD: Integration tests SHOULD use framework-native validation mechanisms (Pydantic BaseModel, FastAPI response_model) to verify API contracts.
- **R-INT-003** SHOULD: Integration tests with async route handlers SHOULD use pytest-asyncio and async/await patterns to accurately represent production concurrency behavior.
- **R-INT-004** MUST: Integration tests MUST properly mock HTTP client calls (requests, httpx, urllib3) to prevent real network calls and external dependencies.
- **R-INT-005** SHOULD: Integration tests SHOULD validate dependency injection patterns (Depends, Security) in FastAPI route handlers.
- **R-INT-006** MUST NOT: Integration tests MUST NOT exercise full production infrastructure or perform end-to-end testing across service boundaries.

### Verify

```bash
# Verify response_model validation patterns in FastAPI fixtures
grep -r 'response_model=' crates/ruff_linter/resources/test/fixtures/fastapi/ | grep -E '(app\.(get|post|put|delete))' | wc -l

# Verify Airflow test fixtures demonstrate Variable.get usage within @task decorated functions
grep -r '@task' crates/ruff_linter/resources/test/fixtures/airflow/ | grep -A 5 'Variable.get' | wc -l

# Verify async route handlers are present in test fixtures
grep -r 'async def' crates/ruff_linter/resources/test/fixtures/ | grep -E '(app\.(get|post))' | wc -l

# Verify pytest-asyncio configuration in test files containing async API handlers
grep -r 'pytest_asyncio' crates/ruff_linter/resources/test/fixtures/ | wc -l

# Verify HTTP client calls are properly mocked (check for mock/patch decorators)
grep -r '@mock\|@patch\|responses\|VCR' crates/ruff_linter/resources/test/fixtures/ | grep -E '(requests|httpx|urllib3)' | wc -l
```

**Accept when:**
- Verify commands return non-zero counts indicating presence of response_model validation patterns in FastAPI fixtures
- Airflow test fixtures demonstrate Variable.get usage within @task decorated functions
- Async route handlers are present in test fixtures, validating concurrent API interaction patterns
- pytest-asyncio configuration is detected in test files with async handlers
- HTTP client calls in test files are wrapped with proper mocking decorators or libraries

<enforcement>
Claude Code MUST NOT skip or defer verification. All integration test files MUST be checked against R-INT-001 through R-INT-006. CI pipeline checks MUST verify pytest-asyncio configuration, framework-native validation usage, and HTTP client mocking. Code review MUST block merges that violate R-INT-004 (uncontrolled network calls) or lack response_model validation per R-INT-002.
</enforcement>