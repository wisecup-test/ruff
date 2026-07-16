# Validate Path Parameters Through Dependency Injection in FastAPI Authorization: Authorization Dependencies Composed

These rules are ALWAYS ACTIVE for all FastAPI async endpoint handlers decorated with @app.get, @app.post, @app.put, @app.delete that extract path parameters, dependency injection functions using Depends() that participate in authorization workflows, and Pydantic BaseModel classes used for parameter validation in authorization contexts.

### Rules

- **R-AUTHZ-DEPS-001** SHOULD: Authorization dependencies SHOULD be composed with validation dependencies using Depends() to establish clear execution order.

### Verify

```bash
# Check for FastAPI endpoints with path parameters missing Depends() validation
grep -r '@app\.(get|post|put|delete).*{.*}' --include='*.py' | xargs -I {} sh -c 'grep -L "Depends(" {}'

# Run authorization path parameter validation tests
python -m pytest tests/test_authorization.py -k 'test_path_param_validation' -v

# Run Ruff linter check for FastAPI validation patterns
ruff check --select FAST003 crates/ruff_linter/resources/test/fixtures/fastapi/
```

**Accept when:**
- All FastAPI endpoints with path parameters used in authorization have corresponding Depends() declarations
- Pydantic validation tests pass for all parameter models used in authorization contexts
- No direct access to request.path_params found in authorization code paths
- Ruff linter detects no missing validation dependencies on endpoints with path parameters
- Code review confirms proper dependency injection for all authorization-related parameters

<enforcement>
Claude Code MUST NOT skip or defer verification. All three verify commands MUST pass before accepting changes. Violations block CI pipeline and pull requests until remediated.
</enforcement>