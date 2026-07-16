# Standardize FastAPI Route Decorator Pattern for Service Endpoint Definitions: Path Parameters Declared

These rules are ALWAYS ACTIVE for all FastAPI application route definitions, APIRouter route definitions, endpoint handler functions, Pydantic models used for request validation and response serialization, and FastAPI dependency injection patterns.

### Rules

- **R-FAST-PATH-001** MUST: Path parameters MUST be declared using curly brace syntax ({param_name}) with optional type constraints ({param_name:path}).

### Verify

```bash
# Count FastAPI route decorators in use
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
- Path parameters in route decorators use curly brace syntax ({param_name})
- Query parameters, headers, and request bodies use FastAPI parameter functions (Query, Header, Body) rather than plain function parameters
- Request/response models inherit from Pydantic BaseModel with typed fields
- Linting rules FAST001, FAST002, FAST003 pass without violations in CI pipeline

<enforcement>
Claude Code MUST NOT skip or defer verification of path parameter declarations against the curly brace syntax requirement.
</enforcement>