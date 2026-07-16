# Standardize FastAPI Route Decorator Pattern for Service Endpoint Definitions: Request Response Validation

These rules are ALWAYS ACTIVE for all FastAPI application route definitions, APIRouter route definitions, endpoint handler functions, Pydantic models used for request validation and response serialization, and FastAPI dependency injection patterns.

### Rules

- **R-FAST-001** MUST: Request/response validation models MUST inherit from Pydantic BaseModel with typed fields.
- **R-FAST-002** MUST: All HTTP endpoint definitions use FastAPI route decorators (@app.get, @app.post, @app.put, @app.delete, @app.patch, @router.get, @router.post, etc.) with explicit path patterns.
- **R-FAST-003** MUST: Query parameters, headers, and request bodies use FastAPI parameter functions (Query, Header, Body, Path, Cookie) rather than plain function parameters.

### Verify

```bash
# Count FastAPI route decorator usage
grep -r '@app\.(get\|post\|put\|delete\|patch)' --include='*.py' | wc -l

# Count FastAPI parameter function imports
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
Claude Code MUST NOT skip or defer verification. All three rules (R-FAST-001, R-FAST-002, R-FAST-003) are mandatory and must be verified before accepting changes to FastAPI endpoint definitions.
</enforcement>