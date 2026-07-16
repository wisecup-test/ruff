# Enforce FastAPI Route Integration Testing with Response Model Validation: Integration Tests Verify

These rules are ALWAYS ACTIVE for all FastAPI route handlers and their corresponding integration tests.

### Rules

- **R-FAST-001** MUST: Integration tests MUST verify route definitions including HTTP method, path pattern, and response model contract for all public API endpoints.

### Verify

```bash
# Count FastAPI routes with explicit response_model declarations
grep -r "response_model=" --include="*.py" | grep -E "@app\.(get|post|put|delete|patch)" | wc -l

# Count integration tests using TestClient
grep -r "TestClient" --include="test_*.py" | wc -l

# Count FastAPI routes using dependency injection
grep -r "Depends(" --include="*.py" | grep -E "@app\.(get|post|put|delete|patch)" | wc -l
```

**Accept when:**
- All FastAPI route handlers declare explicit response_model parameters and have corresponding integration tests
- Integration test suite includes coverage for dependency injection chains and path parameter validation patterns
- Verification commands show consistent presence of response_model declarations, TestClient usage, and Depends() patterns across the codebase

<enforcement>
Claude Code MUST NOT skip or defer verification of FastAPI route integration testing requirements. All public API endpoints MUST have integration tests that verify response models, HTTP methods, path patterns, and dependency injection behavior.
</enforcement>