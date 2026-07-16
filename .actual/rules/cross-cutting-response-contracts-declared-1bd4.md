# Standardize FastAPI Route Decorator Pattern for Service Endpoint Definitions: Response Contracts Declared

These rules are ALWAYS ACTIVE for all FastAPI application route definitions, APIRouter route definitions, endpoint handler functions, Pydantic models used for request validation and response serialization, and FastAPI dependency injection patterns.

### Rules

- **R-FAST-001** SHOULD: Response contracts SHOULD be declared using the `response_model` parameter with Pydantic models or type annotations (e.g., `list[Item]`, `Dict[str, Item]`).

### Verify

```bash
# Count FastAPI route decorators in use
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
- Response contracts are explicitly declared via `response_model` parameter on route decorators

<enforcement>
Claude Code MUST NOT skip or defer verification of response contract declarations in FastAPI route definitions.
</enforcement>