# Validate Path Parameters Through Dependency Injection in FastAPI Authorization: Endpoints Use Path

These rules are ALWAYS ACTIVE for all FastAPI async endpoint handlers decorated with @app.get, @app.post, @app.put, @app.delete that extract path parameters, dependency injection functions using Depends() that participate in authorization workflows, and Pydantic BaseModel classes used for parameter validation in authorization contexts.

### Rules

- **R-PATHPARAM-001** MAY: Endpoints MAY use path type annotations (e.g., {thing_id:path}) to indicate expected parameter formats, but MUST still validate through dependencies.
- **R-PATHPARAM-002** MUST: All FastAPI endpoints with path parameters used in authorization decisions MUST have corresponding Depends() declarations for validation.
- **R-PATHPARAM-003** MUST: Path parameter validation MUST complete before authorization logic executes in the endpoint handler.
- **R-PATHPARAM-004** SHOULD: Use Pydantic BaseModel classes for complex parameter validation with multiple fields; use simple Depends() functions for single-parameter validation.
- **R-PATHPARAM-005** SHOULD: Create reusable validation dependency functions in a shared authorization module (e.g., auth/dependencies.py) that can be imported across endpoints.
- **R-PATHPARAM-006** MUST: No direct access to request.path_params is permitted in authorization code paths; all parameter access MUST go through Depends().
- **R-PATHPARAM-007** SHOULD: Document the dependency chain in endpoint docstrings, especially when multiple Depends() calls are composed.
- **R-PATHPARAM-008** SHOULD: Implement custom exception handlers for Pydantic ValidationError to return consistent 400 Bad Request responses with clear error messages.

### Verify

```bash
# Check for FastAPI endpoints with path parameters missing Depends() validation
grep -r '@app\.(get|post|put|delete).*{.*}' --include='*.py' | xargs -I {} sh -c 'grep -L "Depends(" {}'

# Run path parameter validation tests
python -m pytest tests/test_authorization.py -k 'test_path_param_validation' -v

# Run Ruff linter check for FastAPI path parameter validation patterns
ruff check --select FAST003 crates/ruff_linter/resources/test/fixtures/fastapi/

# Verify no direct request.path_params access in authorization code
grep -r 'request\.path_params' --include='*.py' | grep -E '(auth|authorization)' || echo "No direct path_params access found in authorization code"
```

**Accept when:**
- All FastAPI endpoints with path parameters used in authorization have corresponding Depends() declarations
- Pydantic validation tests pass for all parameter models used in authorization contexts
- No direct access to request.path_params found in authorization code paths
- Ruff linter FAST003 check passes with no violations
- Malformed path parameters are rejected before authorization logic executes

<enforcement>
Claude Code MUST NOT skip or defer verification. All rules in this file are mandatory for code review approval. Violations block CI pipeline and pull request merge until remediated or approved exceptions are documented.
</enforcement>