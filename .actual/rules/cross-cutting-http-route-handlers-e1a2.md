# Standardize FastAPI Route Definition Pattern for Internal API Boundaries: Http Route Handlers

These rules are ALWAYS ACTIVE for all FastAPI application instances, APIRouter instances, and HTTP route handler functions decorated with @app.get, @app.post, @router.get, @router.post, and related FastAPI decorators.

### Rules

- **R-FAST-001** MUST: All HTTP route handlers MUST be defined using FastAPI decorator syntax (@app.get, @app.post, @router.get, @router.post, etc.) with explicit path strings.
- **R-FAST-002** MUST: All route handlers returning structured responses MUST declare an explicit response_model parameter in the decorator.
- **R-FAST-003** MUST: All request/response data structures requiring validation MUST use Pydantic BaseModel subclasses.
- **R-FAST-004** SHOULD: Route handler function signatures SHOULD order parameters as: explicit parameters first, then Query/Path/Body parameters, then Depends parameters.
- **R-FAST-005** SHOULD: Cross-cutting concerns (authentication, authorization) SHOULD be implemented using FastAPI's Depends() and Security() dependency injection utilities.

### Verify

```bash
# Check for route handlers without response_model declarations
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
- Parameter ordering follows the convention: explicit params, then Query/Path params, then Depends params
- Dependency injection is used for all cross-cutting concerns (authentication, authorization)
- mypy type checking passes without errors related to Pydantic model usage

<enforcement>
Claude Code MUST NOT skip or defer verification. All route handlers MUST conform to R-FAST-001 through R-FAST-005. Violations block merge until resolved.
</enforcement>