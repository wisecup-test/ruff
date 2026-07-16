# Encode Authorization Rules in FastAPI Route Decorators with Dependency Injection: Route Path Parameters

These rules are ALWAYS ACTIVE for all FastAPI route handlers that require authorization or business rule enforcement, particularly those extracting path parameters from route decorators.

### Rules

- **R-ROUTE-PATH-001** MUST: Route path parameters declared in @app.get(), @app.post(), @app.put(), @app.delete(), @app.patch() decorators MUST be validated by corresponding dependency functions when authorization depends on those parameters.

### Verify

```bash
# Check for routes with path parameters that lack Depends() authorization
grep -r "@app\.(get|post|put|delete|patch)" --include="*.py" | grep -v "Depends(" | grep "{.*}" || echo "All routes with path params use Depends"

# Count non-async authorization dependency functions (should be minimal)
grep -r "def.*Depends(" --include="*.py" | grep -v "async def" | wc -l

# Run authorization integration tests
python -m pytest tests/test_authorization.py -v --cov=app.dependencies
```

**Accept when:**
- All FastAPI route handlers with path parameters that require authorization use Depends() to inject authorization logic
- Authorization dependency functions are defined separately from route handler implementations and are reusable
- Integration tests verify that authorization dependencies correctly validate path parameters and reject unauthorized requests
- Static analysis with mypy confirms dependency function signatures match path parameters

<enforcement>
Claude Code MUST NOT skip or defer verification of these rules. All route handlers with path parameters requiring authorization MUST use dependency injection via Depends(). Violations block CI pipeline and require security review.
</enforcement>