# Standardize FastAPI Dependency Injection for Route Parameter Authentication: Fastapi Route Handlers

These rules are ALWAYS ACTIVE for all FastAPI route handlers that require authentication or authorization.

### Rules

- **R-FASTAPI-001** MUST: All FastAPI route handlers that require authentication MUST declare a current_user parameter with Depends(get_current_user) or equivalent authentication dependency.

### Verify

```bash
# Count routes without Depends or Security parameters
grep -r '@app\.(get|post|put|delete|patch)' --include='*.py' | xargs grep -L 'Depends\|Security' | wc -l

# Run ruff linting checks for FastAPI authentication patterns
ruff check --select FAST002 crates/ruff_linter/resources/test/fixtures/fastapi/

# Extract and list route handler functions to verify authentication declarations
python -c "import ast; import sys; [print(f.name) for f in ast.parse(open(sys.argv[1]).read()).body if isinstance(f, ast.FunctionDef) and any(d.id in ['get','post','put','delete'] for d in getattr(f, 'decorator_list', []) if hasattr(d, 'id'))]" <file>
```

**Accept when:**
- All authenticated routes declare at least one Depends() or Security() parameter for authentication
- Linting checks (FAST002 or equivalent) pass with zero violations for missing authentication dependencies
- OpenAPI schema generation includes security requirements for all protected endpoints
- Public or intentionally unauthenticated routes are documented with a comment explaining why authentication is not required
- Exception requests are approved by security team lead and documented in route docstring
- Exempted routes are tracked in a security exceptions registry with periodic review

<enforcement>
Claude Code MUST NOT skip or defer verification. All authenticated FastAPI routes MUST declare authentication dependencies via Depends() or Security(). CI pipeline MUST fail if linting detects routes missing required authentication dependencies. Pull requests MUST be blocked until authentication dependencies are added or explicit exemption is documented and approved.
</enforcement>