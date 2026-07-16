# Standardize Integration Testing Patterns for External API Interactions: Integration Tests External

These rules are ALWAYS ACTIVE for integration tests of external API endpoints, including FastAPI route handlers, Airflow task definitions, and HTTP client interactions using requests, httpx, or urllib3 libraries.

### Rules

- **R-INT-001** MUST: Integration tests for external API endpoints MUST validate response models and contract adherence using framework-native validation mechanisms (e.g., FastAPI response_model, Pydantic BaseModel).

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

<enforcement>
Clause R-INT-001 MUST be verified by:
- CI pipeline checks for pytest-asyncio configuration in test files containing async API handlers
- Code review checklist verifies integration tests use framework-native validation (response_model, BaseModel)
- Static analysis tools (ruff) detect HTTP client calls in test files without proper mocking decorators
- CI fails if integration tests make real network calls (detected by pytest-socket)
- Code review blocks merge if integration tests lack response_model validation for API endpoints
- Automated comments flag async route handlers tested with synchronous test patterns

Exceptions may be requested via pull request comment with justification and tech lead tag. Approved exceptions must be documented in test file header with EXC-ID reference and expiration date.
</enforcement>