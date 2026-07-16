# Enforce Django Model Member Declaration Order Convention: Django Model Classes

These rules are ALWAYS ACTIVE for all Django model classes inheriting from `django.db.models.Model` or custom base models that extend `models.Model`, including model classes in application code, test fixtures, and migration files.

### Rules

- **R-DJANGO-001** MUST: Django model classes MUST declare the Meta inner class before any field definitions, methods, or managers.

### Verify

```bash
# Verify using flake8-django DJ012 rule on model files
flake8 --select=DJ012 --extend-ignore='' $(find . -name '*.py' -path '*/models.py' -o -path '*/models/*.py')

# Verify using ruff with DJ012 rule
ruff check --select DJ012 .

# Find all Django model classes for manual inspection
grep -r 'class.*models\.Model' --include='*.py' | head -20
```

**Accept when:**
- All Django model files pass flake8-django DJ012 rule with no violations
- Code review checklist includes model member declaration order verification
- CI pipeline fails on DJ012 violations in pull requests, blocking merge to main branch
- Existing violations are tracked in technical debt backlog with prioritization based on file modification frequency
- Any exceptions are documented inline with EXC-001 reference and reviewed by tech lead

<enforcement>
Claude Code MUST NOT skip or defer verification of Django model member declaration order. All models MUST have Meta declared before fields, managers, and methods. Violations block merge to main branch.
</enforcement>