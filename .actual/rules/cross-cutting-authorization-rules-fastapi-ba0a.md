# Encode Authorization Rules in FastAPI Route Decorators with Dependency Injection: Authorization Rules Fastapi

These rules are ALWAYS ACTIVE for all FastAPI route handlers that require authorization or business rule enforcement, specifically those decorated with @app.get(), @app.post(), @app.put(), @app.delete(), @app.patch() that extract path parameters and require validation and authorization checks.

### Rules

- **R-AUTHZ-001** MUST: Authorization rules for FastAPI route handlers MUST be encoded using the Depends() dependency injection mechanism.
- **R-AUTHZ-002** MUST: Authorization dependency functions MUST be defined separately from route handler implementations to enable reusability across multiple route handlers.
- **R-AUTHZ-003** MUST: All FastAPI route handlers with path parameters that require authorization MUST use Depends() to inject authorization logic.
- **R-AUTHZ-004** SHOULD: Authorization dependency functions SHOULD be defined in a dedicated module (e.g., dependencies.py or auth.py) to centralize business rules.
- **R-AUTHZ-005** SHOULD: Authorization requirements for each route handler SHOULD be documented in docstrings, referencing the dependency functions used.
- **R-AUTHZ-006** SHOULD: Pydantic's Field validators SHOULD be used for complex path parameter validation rules that go beyond type checking.
- **R-AUTHZ-007** MAY: FastAPI's dependency_overrides feature MAY be used in tests to mock authorization dependencies without modifying route handlers.

### Verify

```bash
# Verify all routes with path parameters use Depends()
grep -r "@app\.(get|post|put|delete|patch)" --include="*.py" | grep -v "Depends(" | grep "{.*}" || echo "All routes with path params use Depends"

# Count non-async authorization dependency functions (should be minimal)
grep -r "def.*Depends(" --include="*.py" | grep -v "async def" | wc -l

# Run authorization test suite
python -m pytest tests/test_authorization.py -v --cov=app.dependencies

# Verify dependency function signatures with mypy
mypy app/dependencies.py --strict
```

**Accept when:**
- All FastAPI route handlers with path parameters that require authorization use Depends() to inject authorization logic
- Authorization dependency functions are defined separately from route handler implementations and are reusable
- Integration tests verify that authorization dependencies correctly validate path parameters and reject unauthorized requests
- Static analysis with mypy confirms dependency function signatures match path parameters
- No route handlers with path parameters bypass the standard authorization pattern (except documented exceptions)

<enforcement>
Claude Code MUST NOT skip or defer verification. All routes with path parameters must be audited for proper Depends() usage. Authorization logic must never be embedded directly in route handler bodies. Violations must be flagged during code review and CI pipeline checks must fail until remediated.
</enforcement>