# Encode Authorization Rules in FastAPI Route Decorators with Dependency Injection: Authorization Logic Not

These rules are ALWAYS ACTIVE for all FastAPI route handlers that require authorization or business rule enforcement, particularly those with path parameters extracted from route decorators.

### Rules

- **R-AUTH-001** MUST NOT: Authorization logic MUST NOT be embedded directly in route handler bodies; it MUST be extracted to reusable dependency functions.
- **R-AUTH-002** MUST: Authorization dependency functions MUST be defined separately from route handler implementations and be reusable across multiple routes.
- **R-AUTH-003** MUST: All FastAPI route handlers decorated with @app.get(), @app.post(), @app.put(), @app.delete(), or @app.patch() that extract path parameters requiring authorization MUST use Depends() to inject authorization logic.
- **R-AUTH-004** SHOULD: Authorization dependency functions SHOULD be defined in a dedicated module (e.g., dependencies.py or auth.py) to centralize business rules.
- **R-AUTH-005** SHOULD: Authorization requirements for each route handler SHOULD be documented in docstrings, referencing the dependency functions used.
- **R-AUTH-006** SHOULD: Pydantic's Field validators SHOULD be used for complex path parameter validation rules that go beyond type checking.
- **R-AUTH-007** MAY: FastAPI's dependency_overrides feature MAY be used in tests to mock authorization dependencies without modifying route handlers.

### Verify

```bash
# Check for routes with path parameters that do not use Depends()
grep -r "@app\.(get|post|put|delete|patch)" --include="*.py" | grep -v "Depends(" | grep "{.*}" || echo "All routes with path params use Depends"

# Count non-async authorization dependency functions (should be minimal)
grep -r "def.*Depends(" --include="*.py" | grep -v "async def" | wc -l

# Run authorization test suite
python -m pytest tests/test_authorization.py -v --cov=app.dependencies

# Verify dependency function signatures with static type checking
python -m mypy app/dependencies.py --strict
```

**Accept when:**
- All FastAPI route handlers with path parameters that require authorization use Depends() to inject authorization logic
- Authorization dependency functions are defined separately from route handler implementations and are reusable across multiple routes
- Integration tests verify that authorization dependencies correctly validate path parameters and reject unauthorized requests
- Static type checking with mypy confirms dependency function signatures match path parameters
- Authorization logic is not present in route handler bodies for routes using Depends()

<enforcement>
Claude Code MUST NOT skip or defer verification of these authorization rules. All route handlers with path parameters must be audited for compliance with R-AUTH-001 and R-AUTH-003. Violations MUST be flagged during code review and CI pipeline checks.
</enforcement>