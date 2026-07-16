# Enforce Django Model Member Declaration Order Convention: Module Level Class

These rules are ALWAYS ACTIVE for all Django model classes inheriting from `django.db.models.Model` or custom base models that extend `models.Model`, including model classes in application code, test fixtures, and migration files.

### Rules

- **R-DJ-001** MAY: Module-level or class-level constants (uppercase identifiers) MAY be declared after all methods.
- **R-DJ-002** SHOULD: Follow the recommended member ordering: (1) Meta class, (2) Manager declarations, (3) Field definitions, (4) `__str__` method, (5) `get_absolute_url`, (6) `save`/`delete` overrides, (7) custom methods, (8) constants.
- **R-DJ-003** MUST: Exception EXC-001 applies when a field definition requires a callable or lambda that references a method defined earlier in the class; document such exceptions with inline comments referencing EXC-001.

### Verify

```bash
# Verify DJ012 violations in model files
flake8 --select=DJ012 --extend-ignore='' $(find . -name '*.py' -path '*/models.py' -o -path '*/models/*.py')

# Alternative: use ruff
ruff check --select DJ012 .

# Verify all Django model classes are checked
grep -r 'class.*models\.Model' --include='*.py' | wc -l
```

**Accept when:**
- All Django model files pass flake8-django DJ012 rule with no violations
- Code review checklist includes model member ordering verification
- CI pipeline fails on DJ012 violations in pull requests
- Exceptions are documented with EXC-001 references and reviewed by tech lead

<enforcement>
Claude Code MUST NOT skip or defer verification of DJ012 compliance in Django model classes. All violations must be resolved or explicitly documented as exceptions before merge.
</enforcement>