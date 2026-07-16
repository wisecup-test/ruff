# Adopt @task Decorator for Airflow Task Definition and Message Queue Boundary Isolation: Tasks Not Access

Status: proposed
Date: 2024-01-09
Deciders: Detection Pipeline (automated)

## Activation

This ADR is ACTIVE for all Airflow task definitions and applies to all DAG implementations using the TaskFlow API.

## Context

- The codebase contains 7 files demonstrating consistent use of the Airflow @task decorator from airflow.decorators for defining workflow tasks
- Evidence shows @task decorator usage across test fixtures for Airflow linting rules (AIR202, AIR301, AIR003, AIR304, AIR201), indicating standardized task definition patterns
- The pattern co-occurs with message queue boundary markers (ask, ask()) and context access patterns (get_current_context, **context), suggesting task isolation and inter-task communication requirements
- Files demonstrate integration with Airflow core libraries (airflow.models, airflow.operators, airflow.sdk) and external dependencies (collections, typing, pendulum, datetime)
- The @task decorator appears with configuration parameters (task_id, trigger_rule, retries, start_date) indicating parameterized task behavior control

## Problem Statement

Airflow DAG implementations require a consistent mechanism for defining task boundaries, managing task isolation, and coordinating message passing between workflow components. Without standardized task definition patterns, teams may inconsistently handle context propagation, variable access, and inter-task communication, leading to fragile DAG implementations and difficult-to-maintain workflow code.

## Decision

1. MUST_NOT: Tasks MUST NOT access deprecated context keys (execution_date, next_ds, next_ds_nodash, next_execution_date, prev_ds, prev_ds_nodash, prev_execution_date, prev_execution_date_success, tomorrow_ds, yesterday_ds, yesterday_ds_nodash) without migration plan

## Policy Block

- MUST_NOT Tasks MUST NOT access deprecated context keys (execution_date, next_ds, next_ds_nodash, next_execution_date, prev_ds, prev_ds_nodash, prev_execution_date, prev_execution_date_success, tomorrow_ds, yesterday_ds, yesterday_ds_nodash) without migration plan

In scope:
- All Python functions decorated with @task from airflow.decorators
- All TaskFlow API implementations within Airflow DAGs
- Task functions accessing Airflow context variables or runtime state
- Task functions performing Variable.get() operations
- Task functions with explicit return values used for XCom communication

Out of scope:
- Traditional Airflow operators (BashOperator, PythonOperator) not using TaskFlow API
- DAG-level configuration and scheduling parameters
- Airflow sensor implementations
- Custom operator implementations extending BaseOperator
- Airflow hooks and connection management

Exceptions:
- EXC-001: Legacy DAGs using traditional operator patterns where migration to TaskFlow API is not yet scheduled
- EXC-002: Tasks requiring specialized operator functionality not available in TaskFlow API (e.g., specific sensor types, external system operators)

## Rationale

- The @task decorator provides consistent task boundary definition with 91.61% confidence across 7 analyzed files, demonstrating established pattern adoption
- Decorator-based task definition enables clear separation between task logic and workflow orchestration, improving code maintainability and testability
- Evidence shows co-occurrence with message queue boundaries (ask, ask()) indicating the pattern supports inter-task communication isolation
- Type annotations on task return values (dict, Dict[str, int], Mapping) combined with @task decorator enable static analysis and contract validation

## Consequences

Positive:
- Standardized task definition pattern reduces cognitive load and improves code consistency across DAG implementations
- Explicit task boundaries enable better isolation, testing, and debugging of individual workflow components
- Type-annotated task returns combined with @task decorator enable static analysis tooling (e.g., ruff_linter) to validate workflow contracts
- Decorator parameters (trigger_rule, retries, start_date) provide declarative task behavior configuration at definition site

Negative:
- Teams must learn TaskFlow API patterns and migrate from traditional operator-based DAG definitions
- Decorator-based approach may obscure underlying Airflow operator mechanics for developers unfamiliar with the abstraction
- Type annotation requirements add verbosity to task definitions, particularly for complex return types
- Mixing @task decorator pattern with traditional operators in same DAG creates inconsistent code style

## Alternatives

- Use traditional PythonOperator with python_callable parameter for all task definitions (rejected)
  Rejected because: Traditional operator pattern requires more boilerplate, lacks type safety, and does not provide clean XCom integration. Evidence shows 7 files consistently using @task decorator, indicating established preference for TaskFlow API.
  When valid: Valid for legacy DAGs not yet migrated or when specific operator features unavailable in TaskFlow API
- Create custom task wrapper functions without decorator pattern (rejected)
  Rejected because: Custom wrappers would bypass Airflow's native TaskFlow API, losing integration with Airflow's type checking, XCom handling, and task dependency inference. Would create maintenance burden and diverge from Airflow best practices.
  When valid: Not recommended; use policy exceptions for specialized operator requirements instead
- Mix @task decorator with traditional operators based on task complexity (deferred)
  Rejected because: Not rejected but deferred pending team experience with TaskFlow API migration
  When valid: May be valid during transition period with clear guidelines on when each pattern applies

## Risks

- Incomplete migration from traditional operators to @task decorator creates inconsistent DAG codebases with mixed patterns
  Mitigation: Establish migration timeline with phased approach; use linting rules (AIR series) to detect and flag non-compliant patterns; provide migration guides and examples
  Owner: Engineering team with Airflow platform ownership
- Developers may incorrectly use Variable.get() at DAG definition time instead of task execution time, causing runtime failures
  Mitigation: Implement AIR003 linting rule enforcement in CI; provide clear documentation on Variable.get() usage patterns; use code review checklist items
  Owner: Engineering team and CI/CD pipeline maintainers
- Type annotation requirements may be inconsistently applied, reducing static analysis effectiveness
  Mitigation: Enable mypy or similar type checking in CI pipeline; document type annotation standards for common return patterns (dict, Mapping, custom types); provide type stub examples
  Owner: Engineering team and code quality tooling maintainers

## Implementation Notes

- Import @task decorator from airflow.decorators at module level: from airflow.decorators import task
- For tasks accessing context, use **context parameter or get_current_context() - prefer **context for explicit context key access
- Add type annotations to task return values using typing module types (Dict, Mapping) or built-in types (dict) for XCom contract clarity
- Specify task_id parameter explicitly when task function name does not clearly convey task purpose
- Use trigger_rule parameter for non-default triggering behavior; valid values include 'all_success', 'all_failed', 'all_done', 'none_failed_or_skipped'
- Avoid accessing deprecated context keys; migrate to logical_date instead of execution_date, use data_interval_start/end for date ranges

## Continuation Context


Verify commands:
- grep -r '@task' --include='*.py' crates/ruff_linter/resources/test/fixtures/airflow/ | wc -l
- grep -r 'from airflow.decorators import' --include='*.py' crates/ruff_linter/resources/test/fixtures/airflow/
- python -m pytest -k 'AIR' --collect-only | grep 'test session starts'
- ruff check --select AIR crates/ruff_linter/resources/test/fixtures/airflow/

Accept when:
- All new Airflow task definitions use @task decorator from airflow.decorators
- Linting rules AIR003, AIR202, AIR301, AIR304 pass without violations in CI pipeline
- Tasks accessing Airflow context use **context parameter or get_current_context() consistently
- Type annotations present on task functions returning data structures used for XCom communication

## Enforcement

- Verified by: Automated linting via ruff with AIR rule family enabled in CI pipeline
- Verified by: Code review checklist requiring @task decorator usage verification
- Verified by: Static type checking via mypy or similar tool validating task return type annotations
- Verified by: Pre-commit hooks running ruff linter on modified Airflow DAG files
- Violation handling: CI pipeline fails on ruff AIR rule violations, blocking merge
- Violation handling: Code review process flags non-compliant task definitions for revision
- Violation handling: Automated comments on pull requests identifying specific AIR rule violations with remediation guidance
- Violation handling: Quarterly codebase audits identify legacy patterns requiring migration
- Exception process: Submit exception request via architecture review board with specific DAG identifiers and justification
- Exception process: Document exception in DAG file header comment with approval reference and expiration date
- Exception process: Track exceptions in central registry with migration timeline and ownership assignment
- Exception process: Review exceptions quarterly to assess migration progress and update timelines