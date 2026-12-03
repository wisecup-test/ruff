---
version: 2
name: 1334d7e4-533b-4cdf-a450-4d3e92485a1f-adoption-of-ruff-python-parser-for-python-source-parsing-before-writing-modifying-code-that-depends
description: "Adoption of ruff_python_parser for Python Source Parsing: Before Writing Modifying Code That Depends"
metadata:
  actual:
    adr_id: 1334d7e4-533b-4cdf-a450-4d3e92485a1f
    status: accepted
    candidate_group_id: 92a80c9d-87f1-430f-9fe9-3cf29d6bb8da
    evidence:
      source: deep
  scope:
    root: crates/ruff_python_formatter
    paths:
      - src/expression/**
      - src/statement/**
---

# Adoption of ruff_python_parser for Python Source Parsing: Before Writing Modifying Code That Depends

Date: 2025-05-18
Deciders: Detection Pipeline (automated)

## Scope Paths

Root: `crates/ruff_python_formatter`

Applies to:
- `src/expression/**`
- `src/statement/**`

## Context

- Syntax formatting and code inspection subsystems require a reliable, high-fidelity representation of Python source code including abstract syntax tree nodes and token trivia.
- Standardizing Python source ingestion on a dedicated parsing module avoids fragmented parsing logic across distinct formatting domains.
- Parsing source text into structured module definitions allows downstream formatters and test fixtures to query syntax nodes and token ranges through uniform interfaces.

## Problem Statement

Formatting and validating Python syntax requires transforming raw source code into structured syntax trees and exact token ranges. Without a unified parsing interface, different formatting modules risk implementing redundant, inconsistent, or incomplete parsing mechanisms, leading to divergence in syntax tree representation, trivia handling, and token range calculations.

## Decision

- **R-1334D7E4-001** MUST: Before writing or modifying code that depends on the parsing module, engineers MUST consult the repository dependency manifest and authoritative lock artifact to verify the exact resolved version.

## Policy Block

In scope:

- Subsystems and test harnesses requiring Python source parsing, abstract syntax tree extraction, or token stream inspection.

Out of scope:

- Components performing raw text streaming or formatting operations that operate purely on already resolved formatting elements without source parsing.

## Rationale

- Adopting ruff_python_parser::parse_module as the uniform parsing contract ensures all formatters receive identical AST structures and token stream representations.
- Decoupling syntax parsing into a dedicated library encapsulates grammar rules and tokenization logic, simplifying maintenance when language specifications evolve.
- Direct access to parsed module tokens and trivia ranges supports accurate code formatting without re-tokenizing source strings.

## Consequences

Positive:

- Consistent abstract syntax tree structures and token representations are shared across all formatting units.
- Centralized grammar parsing reduces maintenance overhead and prevents divergent parsing behaviors across modules.
- Unit test suites can reliably generate AST nodes and token ranges using minimal setup boilerplate.

Negative:

- Downstream formatting logic is tightly coupled to the data structures and abstract syntax tree node hierarchy exposed by the parsing module.
- Upstream grammar changes in the parsing library require coordinated updates across all consumers referencing modified AST nodes.

## Alternatives

- Decentralized ad-hoc tokenization and regex-based syntax matching (rejected)
  Rejected because: Ad-hoc parsing lacks full grammar coverage, fails on complex language constructs, and introduces syntax discrepancies between formatting modules.
  When valid: Only viable in lightweight text utilities where full abstract syntax tree comprehension is explicitly unnecessary.
- Generic external third-party parser integration (rejected)
  Rejected because: External generic parsers may not provide the precise token trivia, offset ranges, and performance characteristics required by the formatter.
  When valid: Viable when building multi-language tooling where language-specific parsing depth is not required.

## Risks

- Parser breaking changes in node definitions or token generation can break dependent formatting rules.
  Mitigation: Establish comprehensive integration tests validating parser output and lock parser versions via authoritative dependency lock artifacts.
  Owner: engineering team
- Performance regressions during parsing directly degrade end-to-end formatting throughput.
  Mitigation: Maintain performance benchmarks measuring parse throughput and ensure token stream reuse across formatting passes.
  Owner: engineering team

## Implementation Notes

- DISCOVERY POLICY (MANDATORY): This ADR omits all tool names, file names, commands, package managers, and version numbers. The consumer MUST derive them from the project repository.

LOCK-VERSION GROUNDING (MANDATORY) — before writing code that uses a versioned library, execute in order:
1. Find the dependency manifest in the repo. It declares ranges, not installed versions.
2. Identify the build tool from the manifest.
3. Inspect the repository lock or resolution artifact to determine the exact resolved version. This artifact is authoritative; build-tool output only verifies the active environment matches it.
4. Look up the official documentation, changelog, or public API reference for that exact version. Do not use training-data recall — fetch or search the public internet for version-specific docs.
5. Confirm every API, class, or function you will call exists in that exact version's documentation before using it.
6. For version-sensitive behavior, re-run steps 3-5 per dependency at point of use.
- Invoke ruff_python_parser::parse_module to instantiate module structures and access token collections for trivia processing.
- Extract node ranges and tokens from the parsed output rather than attempting manual string slice offsets.

## Continuation Context

Verify commands:

- Discover the project verification runner from the repository manifest and execute the test suite covering syntax parsing and formatting.
- Execute the repository linting and formatting validation routines to confirm compliance with parser conventions.

Accept when:

- All unit and integration tests exercising ruff_python_parser::parse_module pass without error.
- Syntax parsing accurately exposes tokens, trivia, and abstract syntax tree structures across all test cases.

## Enforcement

- Verified by: Continuous integration test pipelines executing automated parser and formatter test suites.
- Verified by: Peer code review verifying that source parsing uses the approved parser module rather than custom tokenizers.
- Violation handling: Pull requests introducing redundant parsing logic or unauthorized parser dependencies will be blocked until refactored.
- Exception process: Exceptions require formal architectural review and approval from the core engineering team.
