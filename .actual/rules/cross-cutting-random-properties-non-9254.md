# Enforce Django Model Member Declaration Order Convention: Random Properties Non

These rules are ALWAYS ACTIVE for all Django model classes inheriting from `django.db.models.Model` or custom base models that extend `models.Model`, including model classes in application code, test fixtures, and migration files.

### Rules

- **R-DJ-012** MUST NOT: Random properties or non-field attributes MUST NOT be placed between Meta class and field definitions.
  - Exception EXC-001: A field definition requires a callable or lambda that references a method defined earlier in the class.

### Verify

```bash
# Verify using flake8-django DJ012 rule on model files
flake8 --select=DJ012 --extend-ignore='' $(find . -name '*.py' -path '*/models.py' -o -path '*/models/*.py')

# Verify using ruff with DJ012 rule
ruff check --select DJ012 .

# Verify all Django model classes are checked
grep -r 'class.*models\.Model' --include='*.py' | head -20
```

**Accept when:**
- All Django model files pass flake8-django DJ012 rule with no violations
- Code review checklist includes model member ordering verification
- CI pipeline fails on DJ012 violations in pull requests
- Existing violations are tracked in technical debt backlog with prioritization based on file modification frequency
- Any exceptions are documented inline with EXC-001 reference and reviewed by tech lead

<enforcement>
Claude Code MUST NOT skip or defer verification of DJ012 violations in Django model files. All model member ordering violations MUST be resolved or explicitly documented as exceptions before code review approval.
</enforcement>