# Enforce Django Model Member Declaration Order Convention: Custom Business Logic

These rules are ALWAYS ACTIVE for all Django model classes inheriting from `django.db.models.Model` or custom base models that extend `models.Model`, including model classes in application code, test fixtures, and migration files.

### Rules

- **R-DJANGO-001** SHOULD: Custom business logic methods (e.g., `my_method`, `get_absolute_url`, `save` overrides) SHOULD be declared after `__str__` and before constants.

### Verify

```bash
# Verify Django model member ordering using flake8-django DJ012 rule
flake8 --select=DJ012 --extend-ignore='' $(find . -name '*.py' -path '*/models.py' -o -path '*/models/*.py')

# Alternative: Use ruff with DJ012 rule
ruff check --select DJ012 .

# Identify all Django model classes for manual review
grep -r 'class.*models\.Model' --include='*.py' | head -20
```

**Accept when:**
- All Django model files pass flake8-django DJ012 rule with no violations
- Code review checklist includes model member ordering verification
- CI pipeline fails on DJ012 violations in pull requests
- Custom business logic methods appear after `__str__` and before constants in all model classes
- Exceptions are documented inline with EXC-001 reference and reviewed by tech lead

<enforcement>
Claude Code MUST NOT skip or defer verification of Django model member ordering. All models SHOULD follow the canonical ordering: (1) Meta class, (2) Manager declarations, (3) Field definitions, (4) __str__ method, (5) get_absolute_url, (6) save/delete overrides, (7) custom methods, (8) constants. Violations block merge to main branch unless explicitly excepted.
</enforcement>