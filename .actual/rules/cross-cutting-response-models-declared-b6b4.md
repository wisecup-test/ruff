# Standardize FastAPI Route Definition Pattern for Internal API Boundaries: Response Models Declared

These rules are ALWAYS ACTIVE for all FastAPI application instances, APIRouter instances, and HTTP route handler functions decorated with @app.get, @app.post, @router.get, @router.post, and similar FastAPI route decorators.

### Rules

- **R-FAST-001** MUST: Response models MUST be declared using the `response_model` parameter in route decorators when returning structured data.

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
- All route handlers use FastAPI decorators with explicit path strings and `response_model` declarations for structured responses
- Pydantic BaseModel subclasses are used for all request/response data structures requiring validation
- Linter checks (FAST001, FAST002) pass without violations in CI pipeline
- No routes returning structured data lack explicit `response_model` parameter declarations

<enforcement>
Claude Code MUST NOT skip or defer verification. All route handlers returning structured data MUST declare response_model in their decorators. Violations block merge until resolved.
</enforcement>