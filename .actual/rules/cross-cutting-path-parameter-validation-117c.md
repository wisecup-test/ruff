# Validate Path Parameters Through Dependency Injection in FastAPI Authorization: Path Parameter Validation

These rules are ALWAYS ACTIVE for all FastAPI async endpoint handlers decorated with @app.get, @app.post, @app.put, @app.delete that extract path parameters, dependency injection functions using Depends() that participate in authorization workflows, and Pydantic BaseModel classes used for parameter validation in authorization contexts.

### Rules

- **R-PATHPARAM-001** SHOULD: Path parameter validation models SHOULD use Pydantic field validators for domain-specific constraints beyond type checking.

### Verify

```bash
# Check for FastAPI endpoints with path parameters lacking Depends() declarations
grep -r '@app\.(get|post|put|delete).*{.*}' --include='*.py' | xargs -I {} sh -c 'grep -L "Depends(" {}'

# Run path parameter validation tests
python -m pytest tests/test_authorization.py -k 'test_path_param_validation' -v

# Run Ruff linter check for FastAPI path parameter validation patterns
ruff check --select FAST003 crates/ruff_linter/resources/test/fixtures/fastapi/
```

**Accept when:**
- All FastAPI endpoints with path parameters used in authorization have corresponding Depends() declarations
- Pydantic validation tests pass for all parameter models used in authorization contexts
- No direct access to request.path_params found in authorization code paths
- Ruff linter detects no missing validation dependencies on endpoints with path parameters
- Code review confirms proper dependency injection for all authorization-related parameters

<enforcement>
Claude Code MUST NOT skip or defer verification. All three verify commands MUST pass before accepting changes to FastAPI authorization endpoints with path parameters. Violations block CI pipeline and pull requests until remediated or approved exceptions are documented.
</enforcement>