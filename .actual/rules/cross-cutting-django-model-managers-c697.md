# Enforce Django Model Member Declaration Order Convention: Django Model Managers

These rules are ALWAYS ACTIVE for all Django model classes inheriting from `django.db.models.Model` or custom base models that extend `models.Model`, including model classes in application code, test fixtures, and migration files.

### Rules

- **R-DJ-001** MUST: Django model managers (e.g., `objects`) MUST be declared before field definitions.

### Verify

```bash
# Verify using flake8-django DJ012 rule
flake8 --select=DJ012 --extend-ignore='' $(find . -name '*.py' -path '*/models.py' -o -path '*/models/*.py')

# Verify using ruff
ruff check --select DJ012 .

# Find all Django model classes for manual inspection
grep -r 'class.*models\.Model' --include='*.py' | head -20
```

**Accept when:**
- All Django model files pass flake8-django DJ012 rule with no violations
- Code review checklist includes model member ordering verification
- CI pipeline fails on DJ012 violations in pull requests
- Managers are positioned before any field definitions in all model classes
- Documented exceptions reference EXC-001 with inline comments explaining the constraint

<enforcement>
Claude Code MUST NOT skip or defer verification. All Django model files MUST pass DJ012 linting before acceptance. Violations block merge to main branch.
</enforcement>