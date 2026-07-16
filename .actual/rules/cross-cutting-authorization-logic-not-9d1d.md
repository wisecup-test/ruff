# Validate Path Parameters Through Dependency Injection in FastAPI Authorization: Authorization Logic Not

These rules are ALWAYS ACTIVE for all FastAPI async endpoint handlers decorated with @app.get, @app.post, @app.put, @app.delete that extract path parameters, dependency injection functions using Depends() that participate in authorization workflows, and Pydantic BaseModel classes used for parameter validation in authorization contexts.

### Rules

- **R-FASTAPI-AUTH-001** MUST NOT: Authorization logic MUST NOT access raw path parameters without prior validation through the dependency injection chain.

### Verify

```bash
# Check for FastAPI endpoints with path parameters that lack Depends() declarations
grep -r '@app\.(get|post|put|delete).*{.*}' --include='*.py' | xargs -I {} sh -c 'grep -L "Depends(" {}'

# Run authorization path parameter validation tests
python -m pytest tests/test_authorization.py -k 'test_path_param_validation' -v

# Run Ruff linter check for FastAPI path parameter validation patterns
ruff check --select FAST003 crates/ruff_linter/resources/test/fixtures/fastapi/
```

**Accept when:**
- All FastAPI endpoints with path parameters used in authorization have corresponding Depends() declarations
- Pydantic validation tests pass for all parameter models used in authorization contexts
- No direct access to request.path_params found in authorization code paths
- Ruff linter detects no violations of FAST003 path parameter validation patterns

<enforcement>
Claude Code MUST NOT skip or defer verification. All three verification commands must pass before accepting changes to FastAPI authorization endpoints with path parameters.
</enforcement>