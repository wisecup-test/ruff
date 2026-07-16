# Enforce FastAPI Route Integration Testing with Response Model Validation: Response Model Validation

These rules are ALWAYS ACTIVE for all FastAPI route handlers and their corresponding integration tests.

### Rules

- **R-FAST-001** SHOULD: Response model validation SHOULD be tested with both valid and invalid data to verify Pydantic serialization behavior.

### Verify

```bash
# Count FastAPI routes with explicit response_model parameters
grep -r "response_model=" --include="*.py" | grep -E "@app\.(get|post|put|delete|patch)" | wc -l

# Count integration tests using TestClient
grep -r "TestClient" --include="test_*.py" | wc -l

# Count FastAPI routes using Depends() for dependency injection
grep -r "Depends(" --include="*.py" | grep -E "@app\.(get|post|put|delete|patch)" | wc -l
```

**Accept when:**
- All FastAPI route handlers declare explicit response_model parameters and have corresponding integration tests
- Integration test suite includes coverage for dependency injection chains and path parameter validation patterns
- Verification commands show consistent presence of response_model declarations, TestClient usage, and Depends() patterns across the codebase

<enforcement>
Claude Code MUST NOT skip or defer verification of response model validation in FastAPI integration tests.
</enforcement>