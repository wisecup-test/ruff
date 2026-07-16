# Enforce FastAPI Route Integration Testing with Response Model Validation: Route Handlers Depends

These rules are ALWAYS ACTIVE for all FastAPI route handlers that use dependency injection via Depends() and declare response models.

### Rules

- **R-FAST-DEPENDS-001** MUST: Route handlers using Depends() for dependency injection MUST have integration tests that verify the full dependency resolution chain.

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
Claude Code MUST NOT skip or defer verification of integration tests for FastAPI routes using Depends(). All new route handlers with dependency injection MUST include integration tests verifying the full dependency resolution chain before code review approval.
</enforcement>