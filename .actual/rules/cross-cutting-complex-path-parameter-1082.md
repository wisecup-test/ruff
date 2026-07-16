# Encode Authorization Rules in FastAPI Route Decorators with Dependency Injection: Complex Path Parameter

These rules are ALWAYS ACTIVE for all FastAPI route handlers that require authorization or business rule enforcement, particularly those with complex path parameters (e.g., `{thing_id:path}`, `{isbn}`, `{author/title}`).

### Rules

- **R-FASTAPI-AUTH-001** MAY: Complex path parameter patterns (e.g., `{thing_id:path}`) MAY be used when business rules require flexible path matching.
- **R-FASTAPI-AUTH-002** MUST: All FastAPI route handlers with path parameters that require authorization MUST use `Depends()` to inject authorization logic.
- **R-FASTAPI-AUTH-003** SHOULD: Authorization dependency functions SHOULD be defined separately from route handler implementations in a dedicated module (e.g., `dependencies.py` or `auth.py`) to enable reusability.
- **R-FASTAPI-AUTH-004** SHOULD: Authorization dependency functions SHOULD be async to maintain non-blocking performance characteristics for I/O-bound authorization checks.
- **R-FASTAPI-AUTH-005** MUST: Path parameter names in route decorators MUST match dependency function parameter names to ensure correct FastAPI parameter injection.
- **R-FASTAPI-AUTH-006** SHOULD: Complex path parameter validation rules SHOULD use Pydantic Field validators rather than imperative checks in dependency functions.
- **R-FASTAPI-AUTH-007** SHOULD: Route handler docstrings SHOULD document authorization requirements and reference the dependency functions used.

### Verify

```bash
# Verify all routes with path parameters use Depends()
grep -r "@app\.(get|post|put|delete|patch)" --include="*.py" | grep -v "Depends(" | grep "{.*}" || echo "All routes with path params use Depends"

# Count non-async authorization dependency functions (should be minimal)
grep -r "def.*Depends(" --include="*.py" | grep -v "async def" | wc -l

# Run authorization integration tests
python -m pytest tests/test_authorization.py -v --cov=app.dependencies

# Verify dependency function signatures with mypy
mypy app/dependencies.py --strict
```

**Accept when:**
- All FastAPI route handlers with path parameters that require authorization use `Depends()` to inject authorization logic
- Authorization dependency functions are defined separately from route handler implementations and are reusable across multiple routes
- Integration tests verify that authorization dependencies correctly validate path parameters and reject unauthorized requests
- Path parameter names in route decorators match dependency function parameter names
- Authorization dependency functions are async to maintain non-blocking performance
- Static type checking with mypy passes for all dependency function signatures

<enforcement>
Claude Code MUST NOT skip or defer verification. All routes with path parameters must be audited for proper authorization dependency injection. Integration tests must pass before accepting changes.
</enforcement>