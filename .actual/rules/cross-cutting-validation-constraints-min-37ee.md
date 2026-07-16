# Standardize FastAPI Route Decorator Pattern for Service Endpoint Definitions: Validation Constraints Min

These rules are ALWAYS ACTIVE for all FastAPI route definitions, APIRouter definitions, endpoint handler functions, Pydantic models used for request validation and response serialization, and FastAPI dependency injection patterns.

### Rules

- **R-FAST-VAL-001** MAY: Validation constraints (min_length, max_length, description) MAY be specified in Query, Header, and other parameter functions.

### Verify

```bash
# Count FastAPI route decorators across codebase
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
- Validation constraints are optionally applied to parameter functions where appropriate for API clarity

<enforcement>
Claude Code MUST NOT skip or defer verification. All endpoint definitions must be reviewed for compliance with FastAPI decorator patterns and Pydantic model usage.
</enforcement>