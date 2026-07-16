# Standardize FastAPI Dependency Injection for Route Parameter Authentication: Oauth2 Security Schemes

These rules are ALWAYS ACTIVE for all FastAPI route handlers and authentication dependency implementations in this project.

### Rules

- **R-OAUTH2-001** SHOULD: OAuth2 security schemes SHOULD use Security() instead of Depends() to enable automatic OpenAPI security documentation.
- **R-OAUTH2-002** MUST: All authenticated routes MUST declare at least one Depends() or Security() parameter for authentication.
- **R-OAUTH2-003** SHOULD: Create reusable authentication dependency functions (get_current_user, get_oauth2_user) in a central auth module that can be imported across route modules.
- **R-OAUTH2-004** SHOULD: Use FastAPI's Security() for OAuth2 and API key schemes to enable automatic security documentation; use Depends() for custom authentication logic.
- **R-OAUTH2-005** SHOULD: When routes require optional authentication, use Optional[User] type hints and provide default=None to make the dependency optional.
- **R-OAUTH2-006** SHOULD: Leverage FastAPI's app.dependency_overrides in test fixtures to mock authentication dependencies without modifying route code.
- **R-OAUTH2-007** MUST: Public or intentionally unauthenticated routes MUST be documented with a comment explaining why authentication is not required.
- **R-OAUTH2-008** MUST: Exception requests for unauthenticated routes MUST be approved by security team lead and documented in route docstring.
- **R-OAUTH2-009** SHOULD: Establish and document a consistent parameter ordering convention (authentication before business parameters); enforce through code review and style guides.

### Verify

```bash
# Count routes without Depends or Security parameters
grep -r '@app\.(get|post|put|delete|patch)' --include='*.py' | xargs grep -L 'Depends\|Security' | wc -l

# Run ruff linting checks for FastAPI security violations
ruff check --select FAST002 crates/ruff_linter/resources/test/fixtures/fastapi/

# Extract and list all route handler functions
python -c "import ast; import sys; [print(f.name) for f in ast.parse(open(sys.argv[1]).read()).body if isinstance(f, ast.FunctionDef) and any(d.id in ['get','post','put','delete'] for d in getattr(f, 'decorator_list', []) if hasattr(d, 'id'))]" <file>
```

**Accept when:**
- All authenticated routes declare at least one Depends() or Security() parameter for authentication
- Linting checks (FAST002 or equivalent) pass with zero violations for missing authentication dependencies
- OpenAPI schema generation includes security requirements for all protected endpoints
- Public/unauthenticated routes are explicitly documented with comments explaining the exemption
- Security team has approved any exceptions and they are tracked in a security exceptions registry

<enforcement>
Claude Code MUST NOT skip or defer verification. All routes must be audited for authentication dependencies before merge. Violations detected in CI pipeline MUST block pull requests until resolved or explicitly exempted with security team approval.
</enforcement>