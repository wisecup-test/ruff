# Standardize Integration Testing Patterns for External API Interactions: Integration Tests Route

These rules are ALWAYS ACTIVE for integration tests of external API interactions, particularly in FastAPI route handlers, Airflow task definitions, and HTTP client interactions using requests, httpx, or urllib3 libraries.

### Rules

- **R-INTTEST-001** MUST: Integration tests for API route handlers MUST verify dependency injection patterns and parameter binding behavior when using framework DI systems (e.g., FastAPI Depends, Security).
- **R-INTTEST-002** MUST: Integration tests MUST use framework-native validation mechanisms (Pydantic BaseModel, FastAPI response_model) to verify contract boundaries.
- **R-INTTEST-003** MUST: HTTP client calls in integration tests MUST be properly mocked to prevent real network calls and external dependencies.
- **R-INTTEST-004** SHOULD: Async route handlers SHOULD be tested with async test patterns (pytest-asyncio) to accurately reflect production concurrency behavior.
- **R-INTTEST-005** SHOULD: Integration tests SHOULD validate response models, dependency injection patterns, and route parameter handling through integration test scenarios.
- **R-INTTEST-006** MAY: Legacy test fixtures MAY be gradually migrated to new patterns under exception EXC-001.

### Verify

```bash
# Verify response_model validation patterns in FastAPI fixtures
grep -r 'response_model=' crates/ruff_linter/resources/test/fixtures/fastapi/ | grep -E '(app\.(get|post|put|delete))' | wc -l

# Verify Airflow test fixtures demonstrate Variable.get usage within @task decorated functions
grep -r '@task' crates/ruff_linter/resources/test/fixtures/airflow/ | grep -A 5 'Variable.get' | wc -l

# Verify async route handlers are present in test fixtures
grep -r 'async def' crates/ruff_linter/resources/test/fixtures/ | grep -E '(app\.(get|post))' | wc -l

# Verify HTTP client calls are properly mocked (no bare requests/httpx calls in test files)
grep -r 'requests\.|httpx\.' crates/ruff_linter/resources/test/fixtures/ | grep -v '@mock\|@patch\|responses\.' | wc -l
```

**Accept when:**
- Verify commands return non-zero counts indicating presence of response_model validation patterns in FastAPI fixtures
- Airflow test fixtures demonstrate Variable.get usage within @task decorated functions
- Async route handlers are present in test fixtures, validating concurrent API interaction patterns
- HTTP client calls in test files are wrapped with mocking decorators or responses library usage

<enforcement>
Claude Code MUST NOT skip or defer verification. All integration tests MUST comply with R-INTTEST-001 through R-INTTEST-006. Violations detected by CI pipeline checks for pytest-asyncio configuration, code review verification of framework-native validation, and static analysis tools (ruff) detecting unmocked HTTP client calls MUST block merge. Exception requests require pull request comment with justification and tech lead approval, documented with EXC-ID reference and expiration date.
</enforcement>