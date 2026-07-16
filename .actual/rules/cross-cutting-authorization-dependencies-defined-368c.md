# Encode Authorization Rules in FastAPI Route Decorators with Dependency Injection: Authorization Dependencies Defined

These rules are ALWAYS ACTIVE for all FastAPI route handlers that require authorization or business rule enforcement, including all route handlers decorated with @app.get(), @app.post(), @app.put(), @app.delete(), @app.patch() that extract path parameters and require authorization checks.

### Rules

- **R-AUTH-001** SHOULD: Authorization dependencies SHOULD be defined as async functions when they perform I/O operations to maintain non-blocking behavior.

### Verify

```bash
# Check that all routes with path parameters use Depends()
grep -r "@app\.(get|post|put|delete|patch)" --include="*.py" | grep -v "Depends(" | grep "{.*}" || echo "All routes with path params use Depends"

# Count non-async authorization dependency functions
grep -r "def.*Depends(" --include="*.py" | grep -v "async def" | wc -l

# Run authorization integration tests
python -m pytest tests/test_authorization.py -v --cov=app.dependencies
```

**Accept when:**
- All FastAPI route handlers with path parameters that require authorization use Depends() to inject authorization logic
- Authorization dependency functions are defined separately from route handler implementations and are reusable
- Integration tests verify that authorization dependencies correctly validate path parameters and reject unauthorized requests
- Authorization dependency functions performing I/O operations are defined as async functions

<enforcement>
Claude Code MUST NOT skip or defer verification of these authorization dependency rules. All route handlers with path parameters must be checked for proper Depends() usage and async function definitions for I/O-bound operations.
</enforcement>