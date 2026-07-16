# Use @task Decorator for Airflow Task Definition with Context Access: Tasks Use Logical

Status: proposed
Date: 2024-01-09
Deciders: Detection Pipeline (automated)

## Activation

This ADR is always active for all Airflow DAG development and task definition workflows.

## Context

- Airflow task definitions require a consistent pattern for accessing runtime context, configuration variables, and execution metadata across DAG implementations
- The codebase demonstrates widespread use of the @task decorator from airflow.decorators to define Python callable tasks that access context dictionaries containing execution_date, logical_date, and other runtime parameters
- Tasks frequently retrieve configuration through Variable.get() and access context parameters via **context kwargs or get_current_context(), creating a boundary between task logic and Airflow's execution environment
- Type annotations on task return values (dict, Dict[str, int], Mapping) establish contracts for task outputs, particularly when tasks return structured data alongside message queue operations
- The pattern spans 7 files with 91.61% confidence, indicating a standardized approach to task definition and context access in the Airflow codebase

## Problem Statement

Airflow DAG implementations need a consistent, type-safe mechanism for defining tasks that access runtime context, retrieve configuration variables, and return structured outputs while maintaining clear boundaries between task logic and the orchestration framework's execution environment.

## Decision

1. SHOULD: Tasks SHOULD use logical_date from context instead of deprecated execution_date, next_ds, prev_ds, tomorrow_ds, yesterday_ds, and related temporal context keys

## Policy Block

- SHOULD Tasks SHOULD use logical_date from context instead of deprecated execution_date, next_ds, prev_ds, tomorrow_ds, yesterday_ds, and related temporal context keys

In scope:
- All Python functions decorated with @task from airflow.decorators
- Task functions accessing Airflow runtime context via **context or get_current_context()
- Task functions retrieving configuration through airflow.models.Variable.get() or airflow.sdk.Variable.get()
- Task return type annotations for structured outputs (dict, Dict, Mapping, collections.abc.Mapping)
- Task decorator parameters: trigger_rule, retries, start_date, task_id

Out of scope:
- DAG-level configuration and scheduling parameters (@dag decorator)
- Operator-based task definitions (BashOperator, PythonOperator, HttpOperator)
- Sensor implementations (ExternalTaskSensor)
- Task execution internals within Airflow scheduler and executor
- XCom serialization and deserialization mechanisms

Exceptions:
- EXC-001: Legacy DAGs using PythonOperator or BashOperator instead of @task decorator
- EXC-002: Tasks requiring deprecated context keys (execution_date, tomorrow_ds, etc.) for backward compatibility with external systems

## Rationale

- The @task decorator provides a Pythonic, type-safe interface for task definition that integrates with Airflow's execution model while maintaining clear separation between business logic and orchestration concerns
- Standardizing context access through **context parameters and get_current_context() creates a consistent pattern across 7 files, reducing cognitive load and preventing invalid context key access outside DAG execution scope
- Type annotations on task return values (dict, Mapping) establish explicit contracts for structured outputs, enabling static analysis and preventing runtime type errors when tasks return data alongside message queue operations
- Using Variable.get() for configuration retrieval maintains Airflow's abstraction layer over configuration sources, supporting testing, environment-specific overrides, and centralized configuration management

## Consequences

Positive:
- Consistent task definition pattern across all DAG implementations reduces onboarding time and improves code maintainability
- Type-annotated return values enable static analysis tools (ruff_linter) to detect contract violations at development time
- Explicit context parameter declarations make task dependencies on runtime metadata visible in function signatures
- Centralized configuration access through Variable.get() simplifies testing with mocked configuration and supports environment-specific overrides

Negative:
- Decorator-based task definition creates implicit coupling to Airflow's execution model, making tasks less portable to other orchestration frameworks
- Context dictionary access via string keys (context['logical_date']) is not type-safe and can fail at runtime if keys are misspelled or deprecated
- Variable.get() introduces runtime dependency on Airflow metadata database, complicating unit testing without proper mocking infrastructure
- Migration from deprecated context keys (execution_date, tomorrow_ds) to logical_date requires coordinated updates across all DAGs and may break external integrations

## Alternatives

- Use PythonOperator with python_callable instead of @task decorator for task definition (rejected)
  Rejected because: PythonOperator requires more boilerplate code, does not support type annotations for return values, and lacks the ergonomic benefits of decorator-based task definition demonstrated across 7 files
  When valid: Legacy DAGs with existing PythonOperator tasks where migration cost exceeds benefits
- Pass configuration values as DAG parameters or task arguments instead of using Variable.get() (rejected)
  Rejected because: Hardcoding configuration in DAG definitions prevents environment-specific overrides and requires DAG redeployment for configuration changes, violating separation of code and configuration
  When valid: Static configuration values that never change across environments (e.g., task timeout constants)
- Use TaskFlow API with explicit task dependencies via >> operator instead of implicit XCom passing (deferred)
  Rejected because: Not mutually exclusive with @task decorator usage; both patterns can coexist depending on whether tasks need to pass structured data or just coordinate execution order
  When valid: Tasks that coordinate execution order without data dependencies benefit from explicit >> operator syntax

## Risks

- Deprecated context keys (execution_date, tomorrow_ds, yesterday_ds) remain in use across existing DAGs, creating technical debt and potential runtime failures when Airflow removes these keys
  Mitigation: Run ruff_linter AIR301 checks in CI to detect deprecated context key usage; create migration tickets for each violation with priority based on DAG criticality
  Owner: Data Platform Engineering Team
- Tasks accessing invalid context keys outside DAG execution scope (e.g., 'conf' key in standalone task functions) fail at runtime with KeyError
  Mitigation: Implement pre-commit hooks running ruff_linter AIR301 checks; add unit tests verifying task functions handle missing context keys gracefully with context.get() and default values
  Owner: Data Platform Engineering Team
- Variable.get() calls without default values fail when variables are not defined, causing DAG execution failures in new environments
  Mitigation: Enforce Variable.get() calls include default parameter or deserialize_json parameter; document required variables in DAG README files; implement environment validation checks in CI
  Owner: Data Platform Engineering Team

## Implementation Notes

- Use @task decorator from airflow.decorators for all new task definitions; specify operational parameters (trigger_rule, retries, start_date) as decorator arguments
- Access runtime context via **context parameter in task function signature; use context.get('key', default_value) for optional context parameters to handle missing keys gracefully
- Annotate task return types with dict, Dict[str, int], Mapping[str, int], or collections.abc.Mapping when returning structured data to establish explicit output contracts
- Replace deprecated context keys: use logical_date instead of execution_date; calculate date offsets programmatically using pendulum/datetime instead of relying on next_ds, prev_ds, tomorrow_ds, yesterday_ds
- Retrieve configuration through Variable.get() with explicit default parameter or deserialize_json=True for JSON-serialized values; document required variables in DAG-level comments
- Run ruff_linter checks (AIR202, AIR301, AIR003, AIR304) in pre-commit hooks to detect violations: unannotated dict returns, deprecated context keys, Variable.get() in task body, datetime.now() in decorator arguments

## Continuation Context


Verify commands:
- grep -r '@task' --include='*.py' crates/ruff_linter/resources/test/fixtures/airflow/ | wc -l
- grep -r 'def.*\*\*context' --include='*.py' crates/ruff_linter/resources/test/fixtures/airflow/ | wc -l
- grep -r 'Variable\.get' --include='*.py' crates/ruff_linter/resources/test/fixtures/airflow/ | wc -l
- python -m pytest -k 'AIR202 or AIR301 or AIR003' --collect-only | grep 'test session starts'

Accept when:
- All task functions use @task decorator from airflow.decorators (grep finds consistent @task usage across fixture files)
- Tasks accessing runtime context declare **context parameter or call get_current_context() (grep finds context access patterns)
- Configuration retrieval uses Variable.get() with appropriate parameters (grep finds Variable.get calls with default or deserialize_json parameters)
- Ruff linter test suite includes AIR202, AIR301, AIR003, AIR304 checks covering task decorator patterns (pytest collection shows test cases for these rules)

## Enforcement

- Verified by: Pre-commit hooks running ruff_linter with AIR202, AIR301, AIR003, AIR304 rules enabled
- Verified by: CI pipeline static analysis stage failing builds on linter violations
- Verified by: Code review checklist requiring @task decorator usage and type annotations for task return values
- Verified by: Automated test suite validating task context access patterns and Variable.get() usage
- Violation handling: Pre-commit hook failures block commits until violations are resolved or explicitly bypassed with --no-verify flag
- Violation handling: CI pipeline failures require fix commits or documented suppression comments (# noqa: AIR301) with justification
- Violation handling: Code review rejections for new tasks not using @task decorator or missing return type annotations
- Violation handling: Quarterly technical debt review identifies suppressed violations for prioritized remediation
- Exception process: Developer adds inline suppression comment (# noqa: AIR301) with ticket reference explaining why exception is needed
- Exception process: Pull request description documents exception rationale and links to architecture review discussion or product owner approval
- Exception process: Architecture review board evaluates exceptions during weekly triage for patterns indicating need for policy updates
- Exception process: Exceptions are tracked in technical debt backlog with priority based on risk assessment and migration complexity