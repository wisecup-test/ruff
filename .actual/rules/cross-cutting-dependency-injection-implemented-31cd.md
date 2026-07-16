# Standardize FastAPI Route Decorator Pattern for Service Endpoint Definitions: Dependency Injection Implemented

These rules are ALWAYS ACTIVE for all FastAPI application route definitions, APIRouter route definitions, endpoint handler functions, Pydantic models used for request validation and response serialization, and FastAPI dependency injection patterns.

### Rules

- **R-FAST-DI-001** SHOULD: Dependency injection SHOULD be implemented using Depends() for cross-cutting concerns (authentication, authorization, shared resources).

### Verify

```bash
# Count FastAPI route decorators across codebase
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
- Dependency injection for cross-cutting concerns uses Depends() pattern

<enforcement>
Claude Code MUST NOT skip or defer verification. All rules in this file are mandatory for FastAPI endpoint definitions within scope.
</enforcement>