# Validate Path Parameters Through Dependency Injection in FastAPI Authorization: Dependency Injection Functions

These rules are ALWAYS ACTIVE for all FastAPI async endpoint handlers decorated with @app.get, @app.post, @app.put, @app.delete that extract path parameters, and dependency injection functions using Depends() that participate in authorization workflows.

### Rules

- **R-DI-001** MUST: Dependency injection functions that accept path parameters (e.g., takes_thing_id) MUST declare parameter names matching the route path variable names.

### Verify

```bash
# Check for FastAPI endpoints with path parameters that lack Depends() declarations
grep -r '@app\.(get|post|put|delete).*{.*}' --include='*.py' | xargs -I {} sh -c 'grep -L "Depends(" {}'

# Run authorization path parameter validation tests
python -m pytest tests/test_authorization.py -k 'test_path_param_validation' -v

# Run Ruff linter check for FastAPI validation patterns
ruff check --select FAST003 --include='*.py' .
```

**Accept when:**
- All FastAPI endpoints with path parameters used in authorization have corresponding Depends() declarations
- Pydantic validation tests pass for all parameter models used in authorization contexts
- No direct access to request.path_params found in authorization code paths
- Ruff linter detects no missing validation dependencies on endpoints with path parameters

<enforcement>
Claude Code MUST NOT skip or defer verification. All three verification commands must pass before accepting changes to FastAPI authorization code.
</enforcement>