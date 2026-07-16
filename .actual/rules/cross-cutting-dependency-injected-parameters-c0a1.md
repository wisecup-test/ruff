# Standardize FastAPI Route Definition Pattern for Internal API Boundaries: Dependency Injected Parameters

These rules are ALWAYS ACTIVE for all FastAPI application instances, APIRouter instances, HTTP route handler functions, and Pydantic models used for request/response serialization within the configured scope.

### Rules

- **R-FAST-001** SHOULD: Dependency-injected parameters (Depends, Security) SHOULD be positioned after explicit parameters in handler function signatures.
- **R-FAST-002** SHOULD: All route handlers SHOULD use FastAPI decorators with explicit path strings and response_model declarations for structured responses.
- **R-FAST-003** SHOULD: Pydantic BaseModel subclasses SHOULD be used for all request/response data structures requiring validation.

### Verify

```bash
# Check for routes without response_model declarations
grep -r '@app\.(get\|post\|put\|delete)' --include='*.py' | grep -v 'response_model' && echo 'Found routes without response_model' || echo 'OK'

# Check for Query parameters with empty string defaults
grep -r 'Query()' --include='*.py' | grep 'Query("")' && echo 'Found Query with empty string default' || echo 'OK'

# Run FastAPI-specific tests
python -m pytest tests/ -k 'fastapi' -v

# Run linter checks for FAST001, FAST002 rules
python -m ruff check . --select FAST001,FAST002
```

**Accept when:**
- All route handlers use FastAPI decorators with explicit path strings and response_model declarations for structured responses
- Pydantic BaseModel subclasses are used for all request/response data structures requiring validation
- Dependency-injected parameters (Depends, Security) appear after explicit parameters in all handler function signatures
- Linter checks (FAST001, FAST002) pass without violations in CI pipeline
- Static type checking with mypy verifies Pydantic model usage

<enforcement>
Claude Code MUST NOT skip or defer verification. All route handlers MUST be checked for compliance with R-FAST-001, R-FAST-002, and R-FAST-003. Violations MUST be flagged and remediated before code review approval.
</enforcement>