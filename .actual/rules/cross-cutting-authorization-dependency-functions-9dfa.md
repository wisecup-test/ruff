# Encode Authorization Rules in FastAPI Route Decorators with Dependency Injection: Authorization Dependency Functions

These rules are ALWAYS ACTIVE for all FastAPI route handlers that require authorization or business rule enforcement, specifically those decorated with @app.get(), @app.post(), @app.put(), @app.delete(), @app.patch() that extract path parameters and use Depends() for dependency injection.

### Rules

- **R-AUTHZ-001** SHOULD: Authorization dependency functions SHOULD accept path parameters with matching names to enable automatic injection by FastAPI.

### Verify

```bash
# Verify all routes with path parameters use Depends()
grep -r "@app\.(get|post|put|delete|patch)" --include="*.py" | grep -v "Depends(" | grep "{.*}" || echo "All routes with path params use Depends"

# Count non-async dependency functions (should be minimal)
grep -r "def.*Depends(" --include="*.py" | grep -v "async def" | wc -l

# Run authorization test suite
python -m pytest tests/test_authorization.py -v --cov=app.dependencies
```

**Accept when:**
- All FastAPI route handlers with path parameters that require authorization use Depends() to inject authorization logic
- Authorization dependency functions are defined separately from route handler implementations and are reusable
- Integration tests verify that authorization dependencies correctly validate path parameters and reject unauthorized requests
- Static analysis with mypy confirms dependency function signatures match path parameters
- Authorization dependency functions are async to maintain non-blocking performance characteristics

<enforcement>
Claude Code MUST NOT skip or defer verification. All routes with path parameters must be audited for proper authorization dependency injection. CI pipeline MUST fail if linting rules detect routes with path parameters missing Depends(). Pull requests MUST be blocked until code review confirms authorization dependencies are properly implemented.
</enforcement>