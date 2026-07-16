# Standardize FastAPI Route Decorator Pattern for Service Endpoint Definitions: Http Service Endpoints

These rules are ALWAYS ACTIVE for all HTTP service endpoint definitions using FastAPI route decorators, APIRouter definitions, endpoint handler functions, Pydantic models for request/response validation, and FastAPI dependency injection patterns.

### Rules

- **R-FAST-001** MUST: HTTP service endpoints MUST be defined using FastAPI route decorators (@app.get, @app.post, @app.put, @app.delete, @app.patch) or APIRouter route decorators (@router.get, @router.post, etc.) with explicit path patterns.
- **R-FAST-002** MUST: Query parameters, headers, request bodies, and path parameters MUST use FastAPI parameter functions (Query, Header, Body, Path, Cookie) rather than plain function parameters.
- **R-FAST-003** MUST: Request and response models MUST inherit from Pydantic BaseModel with explicitly typed fields for automatic validation and serialization.
- **R-FAST-004** SHOULD: Endpoint handler functions SHOULD use Annotated type hints with FastAPI parameter functions for cleaner syntax (e.g., Annotated[str, Query(description='...')] instead of parameter defaults).
- **R-FAST-005** SHOULD: Route handlers SHOULD be defined in dedicated router modules organized by domain or resource type (e.g., items_router.py, users_router.py).
- **R-FAST-006** SHOULD: Custom dependency functions for common patterns (authentication, pagination, database sessions) SHOULD be implemented and reused via Depends().
- **R-FAST-007** SHOULD: FastAPI applications SHOULD be configured with custom exception handlers to standardize error response formats across all endpoints.
- **R-FAST-008** MAY: Use response_model_exclude_unset=True to omit null fields from responses when appropriate.

### Verify

```bash
# Count FastAPI route decorator usage
grep -r '@app\.(get\|post\|put\|delete\|patch)' --include='*.py' | wc -l

# Verify FastAPI parameter functions are imported and used
grep -r 'from fastapi import' --include='*.py' | grep -E '(Query|Header|Depends|Body)' | wc -l

# Count Pydantic BaseModel definitions
grep -r 'class.*BaseModel' --include='*.py' | wc -l

# Run FastAPI linting rules
python -m pytest tests/ -k 'FAST00' -v
```

**Accept when:**
- All HTTP endpoint definitions use FastAPI route decorators with explicit path patterns
- Query parameters, headers, and request bodies use FastAPI parameter functions (Query, Header, Body) rather than plain function parameters
- Request/response models inherit from Pydantic BaseModel with typed fields
- Linting rules FAST001, FAST002, FAST003 pass without violations in CI pipeline

<enforcement>
Claude Code MUST NOT skip or defer verification. All rules in this file are mandatory for HTTP service endpoint definitions.
</enforcement>