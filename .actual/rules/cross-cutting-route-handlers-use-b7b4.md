# Standardize FastAPI Route Definition Pattern for Internal API Boundaries: Route Handlers Use

These rules are ALWAYS ACTIVE for all FastAPI application instances, APIRouter instances, HTTP route handler functions, and Pydantic models used for request/response serialization within the configured scope.

### Rules

- **R-FAST-001** MUST: All route handlers use FastAPI decorators (@app.get, @app.post, @router.get, @router.post, etc.) with explicit path strings and response_model declarations for structured responses.
- **R-FAST-002** MUST: Pydantic BaseModel subclasses are used for all request/response data structures requiring validation.
- **R-FAST-003** SHOULD: Route handlers delegate to service layer functions, keeping handlers focused on HTTP concerns only.
- **R-FAST-004** SHOULD: Dependency injection functions use FastAPI's Depends() and Security() for cross-cutting concerns like authentication and authorization.
- **R-FAST-005** MAY: Route handlers MAY use generic type hints (list[Item], Dict[str, Item]) for collection response models.
- **R-FAST-006** SHOULD: Parameter ordering in route handler signatures follows the convention: explicit parameters, then Query/Path parameters, then Depends parameters.

### Verify

```bash
# Check for routes without response_model declarations
grep -r '@app\.(get\|post\|put\|delete)' --include='*.py' | grep -v 'response_model' && echo 'Found routes without response_model' || echo 'OK'

# Check for Query parameters with empty string defaults
grep -r 'Query()' --include='*.py' | grep 'Query("")' && echo 'Found Query with empty string default' || echo 'OK'

# Run FastAPI-specific tests
python -m pytest tests/ -k 'fastapi' -v

# Run linter checks for FAST001 and FAST002 rules
python -m ruff check . --select FAST001,FAST002

# Verify Pydantic model usage with mypy
mypy . --strict
```

**Accept when:**
- All route handlers use FastAPI decorators with explicit path strings and response_model declarations for structured responses
- Pydantic BaseModel subclasses are used for all request/response data structures requiring validation
- Linter checks (FAST001, FAST002) pass without violations in CI pipeline
- Service layer pattern is applied with route handlers delegating to service functions
- Parameter ordering follows the documented convention (explicit params, Query/Path params, Depends params)
- Static type checking with mypy verifies Pydantic model usage

<enforcement>
Claude Code MUST NOT skip or defer verification. Automated linter checks (ruff_linter with FAST001, FAST002 rules) in CI pipeline are mandatory. Code review checklist verification for new route handler implementations is required. Static type checking with mypy to verify Pydantic model usage is mandatory. CI pipeline MUST fail on linter violations, blocking merge until resolved.
</enforcement>