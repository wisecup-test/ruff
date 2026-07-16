# Standardize FastAPI Route Definition Pattern for Internal API Boundaries: Query Parameters Use

These rules are ALWAYS ACTIVE for all FastAPI application instances, APIRouter instances, and HTTP route handler functions decorated with @app.get, @app.post, @router.get, @router.post, and similar FastAPI decorators.

### Rules

- **R-FAST-001** SHOULD: Query parameters SHOULD use FastAPI's Query() with explicit defaults rather than relying on implicit parameter defaults.

### Verify

```bash
# Check for routes without response_model declarations
grep -r '@app\.(get\|post\|put\|delete)' --include='*.py' | grep -v 'response_model' && echo 'Found routes without response_model' || echo 'OK'

# Check for Query parameters with empty string defaults
grep -r 'Query()' --include='*.py' | grep 'Query("")' && echo 'Found Query with empty string default' || echo 'OK'

# Run FastAPI-related tests
python -m pytest tests/ -k 'fastapi' -v
```

**Accept when:**
- All route handlers use FastAPI decorators with explicit path strings and response_model declarations for structured responses
- Pydantic BaseModel subclasses are used for all request/response data structures requiring validation
- Query parameters consistently use FastAPI's Query() with explicit defaults
- Linter checks (FAST001, FAST002) pass without violations in CI pipeline

<enforcement>
Claude Code MUST NOT skip or defer verification. Automated linter checks (ruff_linter with FAST001, FAST002 rules) in CI pipeline are mandatory. Code review checklist verification and static type checking with mypy are required. CI pipeline fails on linter violations, blocking merge until resolved.
</enforcement>