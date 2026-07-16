# Standardize FastAPI Route Decorator Pattern for Service Endpoint Definitions: Route Handlers Defined

These rules are ALWAYS ACTIVE for all FastAPI route handler definitions, APIRouter route definitions, and endpoint handler functions that process HTTP requests and return responses.

### Rules

- **R-FAST-001** SHOULD: Route handlers SHOULD be defined as async functions when performing I/O operations.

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
- Route handlers performing I/O operations are defined as async functions

<enforcement>
Claude Code MUST NOT skip or defer verification. Violations block merge in CI pipeline.
</enforcement>