# Encode Authorization Rules in FastAPI Route Decorators with Dependency Injection: Request Validation Models

These rules are ALWAYS ACTIVE for all FastAPI route handlers that require authorization or business rule enforcement, including path parameter validation and dependency injection patterns.

### Rules

- **R-FASTAPI-001** MUST: Request validation models MUST inherit from Pydantic BaseModel to ensure type safety and validation consistency.
- **R-FASTAPI-002** MUST: All FastAPI route handlers with path parameters that require authorization MUST use Depends() to inject authorization logic.
- **R-FASTAPI-003** MUST: Authorization dependency functions MUST be defined separately from route handler implementations to enable reusability.
- **R-FASTAPI-004** MUST: Authorization dependency functions MUST be async def to maintain non-blocking performance characteristics for I/O-bound authorization checks.
- **R-FASTAPI-005** SHOULD: Define authorization dependency functions in a dedicated module (e.g., dependencies.py or auth.py) to centralize business rules.
- **R-FASTAPI-006** SHOULD: Document authorization requirements for each route handler in docstrings, referencing the dependency functions used.
- **R-FASTAPI-007** SHOULD: Use Pydantic's Field validators for complex path parameter validation rules that go beyond type checking.
- **R-FASTAPI-008** MAY: Use FastAPI's dependency_overrides feature in tests to mock authorization dependencies without modifying route handlers.

### Verify

```bash
# Verify all routes with path parameters use Depends()
grep -r "@app\.(get|post|put|delete|patch)" --include="*.py" | grep -v "Depends(" | grep "{.*}" || echo "All routes with path params use Depends"

# Count non-async dependency functions (should be zero or minimal)
grep -r "def.*Depends(" --include="*.py" | grep -v "async def" | wc -l

# Run authorization tests with coverage
python -m pytest tests/test_authorization.py -v --cov=app.dependencies

# Verify Pydantic BaseModel inheritance in validation models
grep -r "class.*BaseModel" --include="*.py" | grep -v "from pydantic"
```

**Accept when:**
- All FastAPI route handlers with path parameters that require authorization use Depends() to inject authorization logic
- Authorization dependency functions are defined separately from route handler implementations and are reusable
- Authorization dependency functions are defined as async def to maintain non-blocking performance
- Integration tests verify that authorization dependencies correctly validate path parameters and reject unauthorized requests
- All request validation models inherit from Pydantic BaseModel
- Authorization logic is centralized in a dedicated module (dependencies.py or auth.py)

<enforcement>
Claude Code MUST NOT skip or defer verification of these rules. All route handlers with path parameters must be audited for proper Depends() usage and async dependency definitions. Static type checking with mypy MUST be run to verify dependency function signatures.
</enforcement>