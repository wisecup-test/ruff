# Standardize Integration Testing Patterns for External API Interactions: Integration Tests External

These rules are ALWAYS ACTIVE for integration tests that interact with external APIs, particularly in FastAPI route handlers, Airflow task definitions, and HTTP client library usage (requests, httpx, urllib3).

### Rules

- **R-INT-001** MUST: Integration tests for external API clients MUST isolate HTTP client calls (requests, httpx, urllib3) to prevent unintended network access during test execution.

### Verify

```bash
# Verify response_model validation patterns in FastAPI fixtures
grep -r 'response_model=' crates/ruff_linter/resources/test/fixtures/fastapi/ | grep -E '(app\.(get|post|put|delete))' | wc -l

# Verify Airflow test fixtures demonstrate Variable.get usage within @task decorated functions
grep -r '@task' crates/ruff_linter/resources/test/fixtures/airflow/ | grep -A 5 'Variable.get' | wc -l

# Verify async route handlers are present in test fixtures
grep -r 'async def' crates/ruff_linter/resources/test/fixtures/ | grep -E '(app\.(get|post))' | wc -l
```

**Accept when:**
- Verify commands return non-zero counts indicating presence of response_model validation patterns in FastAPI fixtures
- Airflow test fixtures demonstrate Variable.get usage within @task decorated functions
- Async route handlers are present in test fixtures, validating concurrent API interaction patterns
- HTTP client calls in test files are properly mocked using decorators or pytest-socket isolation
- Integration tests use framework-native validation (response_model, BaseModel) for contract verification
- Async test patterns use pytest-asyncio with proper fixture scoping

<enforcement>
Claude Code MUST NOT skip or defer verification. CI pipeline checks MUST verify pytest-asyncio configuration in test files containing async API handlers. Code review MUST verify integration tests use framework-native validation. Static analysis tools MUST detect HTTP client calls without proper mocking. Violations result in CI failure if real network calls are detected or if integration tests lack response_model validation.
</enforcement>