# Enforce Django Model Member Declaration Order Convention: Custom Business Logic

Status: proposed
Date: 2024-01-09
Deciders: Detection Pipeline (automated)

## Context

- Django ORM models serve as the primary domain entity definitions, combining data schema, metadata, business logic methods, and manager interfaces in a single class declaration
- The codebase contains multiple Django model classes (StrBeforeFieldModel, ManagerBeforeField, CustomMethodBeforeStr, StrBeforeFieldInheritedModel, ConstantsAreNotFields) that demonstrate varying member declaration orders
- Test fixtures in ruff_linter for flake8_django rule DJ012 explicitly validate model member ordering, indicating this is a recognized linting concern in the Django ecosystem
- Model readability and maintainability depend on consistent structural conventions, as models are frequently read and modified by multiple developers across the application lifecycle

## Problem Statement

Django model classes lack a standardized member declaration order, leading to inconsistent placement of Meta classes, managers, field definitions, __str__ methods, custom methods, and constants across the codebase. This inconsistency reduces code readability, complicates code reviews, and makes it harder for developers to quickly locate specific model components when navigating domain logic.

## Decision

1. SHOULD: Custom business logic methods (e.g., my_method, get_absolute_url, save overrides) SHOULD be declared after __str__ and before constants

## Policy Block

- SHOULD Custom business logic methods (e.g., my_method, get_absolute_url, save overrides) SHOULD be declared after __str__ and before constants

In scope:
- All Django model classes inheriting from django.db.models.Model
- All Django model classes inheriting from custom base models that extend models.Model
- Model classes in application code, test fixtures, and migration files

Out of scope:
- Non-Django Python classes
- Django form classes, serializer classes, or view classes
- Dataclasses or Pydantic models used outside the Django ORM context

Exceptions:
- EXC-001: A field definition requires a callable or lambda that references a method defined earlier in the class

## Rationale

- The evidence shows explicit test cases (DJ012.py) validating member ordering in Django models, indicating this is a recognized best practice enforced by flake8-django linting rules
- Consistent member ordering creates a predictable mental model: metadata first (Meta), then data layer (managers, fields), then presentation (__str__), then behavior (methods), then constants
- The pattern appears across multiple model examples (StrBeforeFieldModel, ManagerBeforeField, StrBeforeFieldInheritedModel) with 93% confidence, suggesting widespread adoption
- Standardized ordering reduces cognitive load during code review and debugging by establishing a canonical location for each model component type

## Consequences

Positive:
- Improved code readability through predictable model structure across the entire codebase
- Faster developer onboarding as new team members learn a single consistent model layout pattern
- Reduced code review friction by eliminating debates about member placement
- Better compatibility with automated linting tools like flake8-django that enforce these conventions

Negative:
- Requires refactoring existing models that do not follow the convention, potentially touching many files
- May conflict with developer muscle memory or personal preferences established in other projects
- Adds one more rule to remember during model creation, increasing initial cognitive overhead
- Edge cases with circular dependencies between methods and fields may require exception handling

## Alternatives

- Allow arbitrary member ordering with no enforced convention (rejected)
  Rejected because: Leads to inconsistent codebase structure, increases cognitive load during code navigation, and conflicts with established Django community practices codified in flake8-django
  When valid: Never valid for team-based projects; only acceptable for solo prototypes
- Enforce alphabetical ordering of all model members (rejected)
  Rejected because: Breaks semantic grouping (e.g., separating related fields, placing Meta far from fields), reduces readability, and does not align with Django community conventions
  When valid: Not applicable to Django models
- Use a custom model base class that enforces ordering through metaclass validation (deferred)
  Rejected because: Adds runtime overhead and complexity; static linting is sufficient for this concern
  When valid: Could be reconsidered if linting tools prove insufficient or if runtime introspection is needed for documentation generation

## Risks

- Large-scale refactoring of existing models may introduce regressions or merge conflicts in active feature branches
  Mitigation: Implement incrementally, starting with new models and high-traffic modules; use automated refactoring tools; schedule refactoring during low-activity periods
  Owner: Engineering team lead
- Developers may not be aware of the convention and continue creating models with inconsistent ordering
  Mitigation: Integrate flake8-django DJ012 rule into CI pipeline; add pre-commit hooks; document convention in team style guide; include in code review checklist
  Owner: DevOps and engineering team
- Edge cases with complex field definitions (e.g., ForeignKey with string references, callable defaults) may create legitimate ordering conflicts
  Mitigation: Document exception process; maintain list of known edge cases; allow inline comments to explain deviations; review exceptions quarterly
  Owner: Architecture review board

## Implementation Notes

- Configure flake8-django in the project's .flake8 or pyproject.toml with DJ012 rule enabled to automatically detect ordering violations
- Recommended ordering: (1) Meta class, (2) Manager declarations, (3) Field definitions, (4) __str__ method, (5) get_absolute_url, (6) save/delete overrides, (7) custom methods, (8) constants
- Use automated refactoring tools or IDE features to reorder existing model members; verify with test suite after each batch of changes
- Add model ordering examples to the project's style guide or CONTRIBUTING.md with before/after code samples from the test fixtures

## Continuation Context


Verify commands:
- flake8 --select=DJ012 --extend-ignore='' $(find . -name '*.py' -path '*/models.py' -o -path '*/models/*.py')
- grep -r 'class.*models\.Model' --include='*.py' | xargs -I {} python -c "import ast; print('Check: {}')"
- ruff check --select DJ012 .

Accept when:
- All Django model files pass flake8-django DJ012 rule with no violations
- Code review checklist includes model member ordering verification
- CI pipeline fails on DJ012 violations in pull requests

## Enforcement

- Verified by: Automated linting via flake8-django DJ012 rule in CI pipeline
- Verified by: Pre-commit hooks running ruff or flake8 with DJ012 enabled
- Verified by: Code review checklist item for model structure validation
- Violation handling: CI build fails on DJ012 violations, blocking merge to main branch
- Violation handling: Developers receive immediate feedback via pre-commit hook with suggested fix
- Violation handling: Existing violations tracked in technical debt backlog with prioritization based on file modification frequency
- Exception process: Developer documents the ordering conflict in inline comment with EXC-001 reference
- Exception process: Tech lead reviews exception during pull request, verifying legitimate technical constraint
- Exception process: Exception logged in architecture decision log with rationale and review date