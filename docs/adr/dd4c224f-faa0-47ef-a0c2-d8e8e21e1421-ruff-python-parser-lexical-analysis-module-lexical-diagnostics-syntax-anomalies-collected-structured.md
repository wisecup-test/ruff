---
version: 2
name: dd4c224f-faa0-47ef-a0c2-d8e8e21e1421-ruff-python-parser-lexical-analysis-module-lexical-diagnostics-syntax-anomalies-collected-structured
description: "ruff_python_parser Lexical Analysis Module: Lexical Diagnostics Syntax Anomalies Collected Structured"
metadata:
  actual:
    adr_id: dd4c224f-faa0-47ef-a0c2-d8e8e21e1421
    status: accepted
    candidate_group_id: 5cf04764-5e28-4871-a4d6-bd2173bec4ba
    evidence:
      source: deep
  scope:
    root: crates/ruff_python_parser
    paths:
      - src/**
---

# ruff_python_parser Lexical Analysis Module: Lexical Diagnostics Syntax Anomalies Collected Structured

Date: 2025-05-15
Deciders: Detection Pipeline (automated)

## Scope Paths

Root: `crates/ruff_python_parser`

Applies to:
- `src/**`

## Context

- The parsing infrastructure must process Python source text originating from both traditional source files and interactive notebook environments containing custom escape commands.
- Modern Python grammar supports multiple string interpolation syntax variants that share delimiter and expression embedding mechanics.
- Tooling and diagnostic consumers require resilient tokenization capable of collecting multiple syntax errors in a single lexical analysis pass.

## Problem Statement

Tokenizing Python source code across both standard script modules and interactive notebook cells requires a unified lexical analyzer that can accommodate environment-specific syntax variations without duplicating grammar scanning logic or failing catastrophically on malformed input.

## Decision

- **R-DD4C224F-001** MUST: Lexical diagnostics and syntax anomalies MUST be collected into structured LexicalError collections returned by finish rather than terminating token generation prematurely.

## Policy Block

In scope:

- Source code tokenization and lexical analysis pipelines.
- Python source processing supporting standard module and interactive notebook parsing.

Out of scope:

- High-level AST generation and semantic analysis phases occurring downstream of tokenization.
- Non-Python source code parsing pipelines.

## Rationale

- Parameterizing tokenization by parsing Mode allows standard Python modules and interactive notebook cells to share a single lexical state machine without divergent lexer implementations.
- Consolidating string interpolation mechanics under unified representations prevents divergence in delimiter tracking, bracket matching, and format specifier tokenization across string variants.
- Emitting structured diagnostics via deferred completion ensures resilient parsing capable of collecting multiple lexical errors for tooling diagnostics.

## Consequences

Positive:

- Provides uniform lexical token streams across standard scripts and interactive notebook environments.
- Enables resilient error reporting where tokenization continues past initial errors to capture multi-diagnostic feedback.
- Shared string interpolation logic reduces maintenance overhead across string formatting syntax variants.

Negative:

- Callers must explicitly supply execution mode configurations and manage offset tracking when invoking lexer instances.
- Deferred diagnostic collection requires consumers to explicitly inspect the error collection returned upon lexer completion.

## Alternatives

- Separate specialized lexer implementations for standard Python modules and interactive notebook sessions. (rejected)
  Rejected because: Duplicating core tokenization logic across dedicated lexers increases maintenance complexity and risks behavioral divergence across common grammar constructs.
  When valid: Only valid if the interactive syntax grammar diverges fundamentally from the base language grammar without overlapping token structures.
- Fail-fast tokenization that aborts parsing immediately upon encountering the first lexical syntax error. (rejected)
  Rejected because: Halting on the initial error prevents diagnostic tooling from reporting comprehensive syntax errors across an entire source buffer in a single pass.
  When valid: Valid in constrained batch compilers where only the primary diagnostic message is displayed to the user.

## Risks

- Complex state management during nested interpolated string lexing leading to delimiter stack inconsistencies.
  Mitigation: Maintain comprehensive unit and snapshot test suites covering deeply nested expressions, multiline format specs, and edge-case delimiters.
  Owner: Parser Engineering Team
- Lexer regression or panic on unexpected byte-order marks or invalid character sequences.
  Mitigation: Enforce boundary validation and fuzz testing across various source encodings and invalid token sequences.
  Owner: Parser Engineering Team

## Implementation Notes

- DISCOVERY POLICY (MANDATORY): This ADR omits all tool names, file names, commands, package managers, and version numbers. The consumer MUST derive them from the project repository.

LOCK-VERSION GROUNDING (MANDATORY) — before writing code that uses a versioned library, execute in order:
1. Find the dependency manifest in the repo. It declares ranges, not installed versions.
2. Identify the build tool from the manifest.
3. Inspect the repository lock or resolution artifact to determine the exact resolved version. This artifact is authoritative; build-tool output only verifies the active environment matches it.
4. Look up the official documentation, changelog, or public API reference for that exact version. Do not use training-data recall — fetch or search the public internet for version-specific docs.
5. Confirm every API, class, or function you will call exists in that exact version's documentation before using it.
6. For version-sensitive behavior, re-run steps 3-5 per dependency at point of use.
- Instantiate the lexer by providing the input text slice along with the designated parsing mode and initial text size offset, pulling tokens iteratively until reaching end-of-file.
- Ensure test suites maintain snapshot coverage over both successful token streams and structured error collections across all supported execution modes.

## Continuation Context

Verify commands:

- Discover and run the repository's test runner across parser test suites to execute all lexer unit and snapshot assertions.
- Discover and execute the repository linter and static verification checks to confirm parser module compliance.

Accept when:

- All parser unit and snapshot test suites pass without regressions across all supported parsing modes.
- Lexical analysis accurately produces expected token sequences and structured diagnostic errors for all test fixtures.

## Enforcement

- Verified by: Continuous integration test suites executing snapshot and unit tests for parser components.
- Verified by: Automated code review and static analysis checking adherence to parser module contracts.
- Violation handling: Pull requests introducing unhandled lexical errors, broken snapshots, or unparameterized lexer invocations are blocked from merging.
- Exception process: Architectural exceptions must be reviewed and approved by the core parsing maintainers with accompanying test justifications.
