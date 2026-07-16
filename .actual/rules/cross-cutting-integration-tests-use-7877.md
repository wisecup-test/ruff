# Enforce FastAPI Route Integration Testing with Response Model Validation: Integration Tests Use

These rules are ALWAYS ACTIVE for all FastAPI route handlers and their corresponding integration test suites.

### Rules

- **R-FAST-INT-001** MAY: Integration tests MAY use FastAPI TestClient or equivalent HTTP client libraries to simulate real request-response cycles.
- **R-FAST-INT-002** MUST: All FastAPI route handlers MUST declare explicit `response_model` parameters on route decorators.
- **R-FAST-INT-003** MUST: Integration tests MUST verify response model contracts, dependency injection behavior, and path parameter validation patterns.
- **R-FAST-INT-004** SHOULD: Integration tests SHOULD be organized by API resource or domain boundary rather than by technical layer.
- **R-FAST-INT-005** SHOULD: Reusable fixtures and factory functions SHOULD be provided for common Pydantic models and dependency injection patterns.

### Verify

```bash
# Count FastAPI routes with explicit response_model declarations
grep -r "response_model=" --include="*.py" | grep -E "@app\.(get|post|put|delete|patch)" | wc -l

# Count integration tests using TestClient
grep -r "TestClient" --include="test_*.py" | wc -l

# Count FastAPI routes using Depends() for dependency injection
grep -r "Depends(" --include="*.py" | grep -E "@app\.(get|post|put|delete|patch)" | wc -l
```

**Accept when:**
- All FastAPI route handlers declare explicit `response_model` parameters and have corresponding integration tests
- Integration test suite includes coverage for dependency injection chains and path parameter validation patterns
- Verification commands show consistent presence of `response_model` declarations, TestClient usage, and `Depends()` patterns across the codebase
- New FastAPI routes include integration tests that verify the full request-response cycle

<enforcement>
Claude Code MUST NOT skip or defer verification of these rules. Pull requests with new FastAPI routes lacking `response_model` declarations or missing integration tests MUST be flagged for remediation before merge.
</enforcement>