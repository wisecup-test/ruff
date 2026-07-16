# Validate Path Parameters Through Dependency Injection in FastAPI Authorization: Path Parameters Used

These rules are ALWAYS ACTIVE for all FastAPI async endpoint handlers decorated with @app.get, @app.post, @app.put, @app.delete that extract path parameters, dependency injection functions using Depends() that participate in authorization workflows, and Pydantic BaseModel classes used for parameter validation in authorization contexts.

### Rules

- **R-PATHPARAM-001** MUST: Path parameters used in authorization decisions MUST be validated through Pydantic BaseModel classes or explicit Depends() functions before authorization checks execute.

### Verify

```bash
# Check for FastAPI endpoints with path parameters that lack Depends() validation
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
- Ruff linter FAST003 rule passes without violations

<enforcement>
Claude Code MUST NOT skip or defer verification. CI pipeline MUST fail if Ruff detects missing validation dependencies on endpoints with path parameters. Pull requests MUST be blocked until code review confirms proper dependency injection for authorization-related parameters.
</enforcement>