# Enforce Django Model Member Declaration Order Convention: Django Model Field

These rules are ALWAYS ACTIVE for all Django model classes inheriting from `django.db.models.Model` or custom base models that extend `models.Model`, including model classes in application code, test fixtures, and migration files.

### Rules

- **R-DJ-012** MUST: Django model field definitions (instances of `models.Field` subclasses) MUST be declared before the `__str__` method.

### Verify

```bash
# Verify using flake8-django DJ012 rule
flake8 --select=DJ012 --extend-ignore='' $(find . -name '*.py' -path '*/models.py' -o -path '*/models/*.py')

# Verify using ruff with DJ012 rule
ruff check --select DJ012 .

# Verify all Django model files pass linting
grep -r 'class.*models\.Model' --include='*.py' | head -20
```

**Accept when:**
- All Django model files pass flake8-django DJ012 rule with no violations
- Code review checklist includes model member ordering verification
- CI pipeline fails on DJ012 violations in pull requests
- Recommended ordering is followed: (1) Meta class, (2) Manager declarations, (3) Field definitions, (4) `__str__` method, (5) `get_absolute_url`, (6) save/delete overrides, (7) custom methods, (8) constants

<enforcement>
Claude Code MUST NOT skip or defer verification. All Django model files MUST pass DJ012 linting before acceptance. Violations block merge to main branch.
</enforcement>