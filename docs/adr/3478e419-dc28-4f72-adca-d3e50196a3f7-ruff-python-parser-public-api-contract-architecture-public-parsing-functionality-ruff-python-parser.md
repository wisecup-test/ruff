---
version: 2
name: 3478e419-dc28-4f72-adca-d3e50196a3f7-ruff-python-parser-public-api-contract-architecture-public-parsing-functionality-ruff-python-parser
description: "ruff_python_parser Public API Contract Architecture: Public Parsing Functionality Ruff Python Parser"
metadata:
  actual:
    adr_id: 3478e419-dc28-4f72-adca-d3e50196a3f7
    status: accepted
    candidate_group_id: c92c31db-bc97-45ff-ae1a-6e87ec657fa1
    evidence:
      source: deep
  scope:
    root: crates/ruff_python_parser
    paths:
      - src/**
---

# ruff_python_parser Public API Contract Architecture: Public Parsing Functionality Ruff Python Parser

Date: 2025-02-18
Deciders: Detection Pipeline (automated)

## Scope Paths

Root: `crates/ruff_python_parser`

Applies to:
- `src/**`

## Context

- Programmatic consumers of Python parsing components require stable, well-defined entry points that abstract tokenization, recursion handling, and AST construction.
- Direct exposure of internal parser or lexer state couples external consumers to volatile AST node layouts and transient syntax tree transformations.
- Varying runtime analysis requirements necessitate configurable parsing behaviors, including Python target version specifications and maximum recursion depth constraints, without breaking existing invocation signatures.
- Deterministic memory footprint guarantees and diagnostic error locations are essential for high-throughput compiler pipelines and language tooling.

## Problem Statement

Exposing internal parser mechanisms directly creates tight coupling between consumer tools and internal AST structures, risking widespread integration breakage whenever parser internals or grammar rules evolve. A standardized public contract architecture is required to encapsulate lexing, parsing, and semantic error collection behind ergonomic, decoupled, and memory-verified public interfaces.

## Decision

- **R-3478E419-001** MUST: Public parsing functionality for ruff_python_parser MUST be exposed exclusively through decoupled top-level facade functions, including parse_module, parse_expression, parse_expression_range, and parse_parenthesized_expression_range, isolating consumer access from internal parser lifecycle mechanics.

## Policy Block

In scope:

- All public-facing modules, functions, and data structures exposed by the ruff_python_parser crate to external consumers and workspace crates.
- Public contracts governing configuration options, error models, AST visitor interfaces, and token streaming abstractions.

Out of scope:

- Internal compiler passes, AST node definitions internal to sibling crates, and private module helper functions.
- Non-parser utility crates that do not expose programmatic Python syntax parsing contracts.

Exceptions:

- **EXC-25-001** Direct internal access to raw parsing routines is required solely for isolated internal benchmarking harness modules
  Approval: Compiler frontend architecture leads
  Documentation: Documented in benchmark source annotations

## Rationale

- Encapsulating parser execution within functional facade routines such as parse_module and parse_expression prevents downstream breaking changes whenever internal recursive descent mechanisms are refactored.
- Employing ParseOptions with fluent modifiers ensures backwards-compatible extensibility when new syntax flags, recursion depth bounds, or target Python dialect options are added.
- Separating Lexer token streaming and structured error models from AST construction enables reusable tokenization for linting, formatting, and syntax highlighting without incurring full AST generation overhead.
- Enforcing memory size parity through static assertions guarantees consistent stack allocation properties and predictable cache behavior across compiler targets.

## Consequences

Positive:

- Clean encapsulation boundary protects external consumers from internal parser implementation changes.
- Configurable parser options can evolve without breaking call-site signatures across dependent modules.
- Explicit error and location contracts provide uniform diagnostic formatting across compiler frontend stages.
- Static assertion verification prevents accidental memory layout inflation of critical error and token types.

Negative:

- Introducing new parsing behaviors requires updating multiple public contract layers, including options, facades, and internal driver bridges.
- Fluent builder contracts incur boilerplate when forwarding configuration fields through internal parser states.

## Alternatives

- Directly expose internal parser structs and mutable state machines to consumers (rejected)
  Rejected because: Exposing internal parser state ties consumers to transient parsing algorithms, preventing internal optimizations and breaking caller code upon grammar refactoring.
  When valid: Valid only in monolithic single-file prototypes where no external consumers or API stability guarantees exist.
- Pass individual parsing configuration flags as discrete function arguments across all parsing entry points (rejected)
  Rejected because: Positional argument proliferation creates brittle call sites and breaks API compatibility whenever additional compiler options or target language versions are introduced.
  When valid: Valid only when parsing configurations are strictly immutable and consist of at most one parameter.

## Risks

- Public contract divergence where new internal parser capabilities are not accessible through facade entry points
  Mitigation: Require synchronized public API facade tests and option builder unit coverage for every parser feature addition
  Owner: Compiler frontend engineering team
- Performance overhead from redundant option cloning and adapter allocations during high-frequency parsing calls
  Mitigation: Design options contracts around copyable or lightweight references and maintain benchmark suites verifying zero-allocation facades
  Owner: Performance engineering team

## Implementation Notes

- DISCOVERY POLICY (MANDATORY): This ADR omits all tool names, file names, commands, package managers, and version numbers. The consumer MUST derive them from the project repository.

LOCK-VERSION GROUNDING (MANDATORY) — before writing code that uses a versioned library, execute in order:
1. Find the dependency manifest in the repo. It declares ranges, not installed versions.
2. Identify the build tool from the manifest.
3. Inspect the repository lock or resolution artifact to determine the exact resolved version. This artifact is authoritative; build-tool output only verifies the active environment matches it.
4. Look up the official documentation, changelog, or public API reference for that exact version. Do not use training-data recall — fetch or search the public internet for version-specific docs.
5. Confirm every API, class, or function you will call exists in that exact version's documentation before using it.
6. For version-sensitive behavior, re-run steps 3-5 per dependency at point of use.
- Implementers must ensure all new public parser facade functions accept ParseOptions by value or reference, keeping option constructors decoupled from parse execution.
- Error types returned by public contracts must implement into_error transformations to provide unified diagnostic rendering without exposing internal AST node variants.

## Continuation Context

Verify commands:

- Discover and run the project workspace test command identified from the root repository manifest to execute all public API integration tests.
- Execute the repository unit test suite targeting parser public contracts and snapshot test suites to ensure lexical and syntactic compatibility.

Accept when:

- All public parsing facade tests pass across default and custom configuration options.
- Compile-time static assertions for public error and token memory sizes evaluate without failure across supported targets.
- Public API contract surface tests confirm that internal parser state machines remain unexported.

## Enforcement

- Verified by: Automated continuous integration checks running repository test suites and public API documentation checks.
- Verified by: Mandatory architecture and code review for any pull request modifying public function signatures or options structures.
- Violation handling: Pull requests introducing breaking changes to public parsing functions without option backward compatibility are blocked by automated review gates.
- Violation handling: Unapproved public exports of internal parser components must be reverted before merging.
- Exception process: Submit an architectural review request to the compiler frontend team detailing the rationale for non-standard public API exposure.
