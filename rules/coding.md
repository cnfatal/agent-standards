---
trigger: always_on
description: Everyday coding discipline covering reuse-first implementation, no defensive programming, root-cause fixes, lifecycle and cancellation ownership, naming, linked refactors, and mandatory pre-delivery simplification audit.
---

# Coding rules

Apply these rules on every code change, bug fix, refactor, and code review,
alongside `design.md` and the applicable language/framework rules.

## Trace and reuse before editing

- Start from a real caller entry point and trace to the domain result. Read
  the owning module's interfaces, tests, and caller `README.md` to inventory
  affected declarations, call paths, adapters, tests, and docs before editing.
- **Reuse existing capabilities before hand-rolling.** Check sibling
  repositories, the standard library, and installed dependencies before
  writing custom HTTP/OIDC clients, backoff loops, goroutine lifecycle loops
  (prefer structured concurrency such as `errgroup`), wire codecs, or build
  files (`Dockerfile`, `Makefile`).
- For a bug fix, trace the symptom with a reproduction or direct evidence to
  where the required guarantee fails and fix the cause at its owner.
- When implementation surfaces an unresolved decision about caller-visible
  behavior, state transitions, failure guarantees, or compatibility, settle it
  under `design.md` before coding.

## Validation and no defensive programming

- **Defensive programming inside the domain is prohibited.** Validate each
  domain rule once where its owner establishes the value; internal functions
  and downstream modules trust established invariants. Let programmer errors
  and impossible internal states fail at their natural use point, then fix the
  violating owner.
- Prohibit speculative nil checks, input normalization, arbitrary limits,
  copies, silent fallbacks, guessed retries, recovery branches, or redundant
  pre-validation of errors already produced clearly by the standard library.
  Add protective handling only when required by an explicit public contract, a
  protocol or security boundary, or a reproduced failure.
- A rare failure does not justify an extra path, state, or compensation step
  when callers can retry or an existing mechanism bounds the consequence; keep
  one path and let the failure surface.
- At an external seam, validate only the structure, protocol, and security
  rules that seam owns, then map to the owning domain input so external
  representations do not leak inward.
- **Configuration normalization**: validate external configuration with a
  schema at the entry boundary, rejecting unknown keys and invalid types
  before constructing runtime values. Derive one typed result from the
  validated value instead of hand-coding repeated conditional spreads; keep
  reading, validation, normalization, and runtime assembly separate.

## Root-cause fixes, lifecycle, and cancellation ownership

- **Fix the root cause, never the symptom.** Do not mask failures with
  guessed retry counts, repeated polling, sleeps, timing margins, magic
  thresholds, or branches tailored only to pass the current reproduction.
  Every synchronization, retry, or fallback must cite the explicit invariant,
  public contract, or protocol guarantee in a comment. When a dependency
  cannot uphold a guarantee, narrow the capability or redesign the seam.
- **Establish required invariants at construction.** Required identities and
  configuration (such as a node's local host or mandatory dependencies) must
  be validated and fixed when the object is constructed rather than patched
  lazily during runtime calls.
- **Enforce symmetric lifecycle ownership.** The module or scope that
  initializes, opens, or allocates a resource owns its teardown; do not leak
  partial initialization or teardown flags to callers.
- **Propagate cancellation cleanly.** Blocking I/O, loops, and workers inside
  structured concurrency (`errgroup`, scoped tasks) must respond directly to
  context cancellation. Never patch an unresponsive routine by layering
  redundant `defer cancel()` calls or extra watchdog goroutines on top.

## Naming and declarations

- Base every name on the concept it currently owns and its caller-observable
  semantics; use one term per concept across code, config, tests, and docs.
  Keep internal protocol, persistence, or mechanism vocabulary inside its
  owning adapter.
- Name domain results by their domain concept (`Organization`), domain inputs
  as `<Operation>Input` (`CreateOrganizationInput`), optional query/execution
  controls as `<Operation>Options` (`ListOrganizationsOptions`), and differing
  wire representations as `Request` / `Response`. Qualify persistence types by
  their package namespace (`store.User`).
- Name variables and parameters by their local role (`old`, `current`,
  `target`, `result`, `existing`) rather than repeating a type already
  explicit in the declaration. Keep meaningful parameter names and contract
  comments (ordering, pagination, mutation, ownership) on every interface
  method declaration.

## Refactoring, file organization, and linked cleanup

- Organize files around cohesive domain behavior. Prefer extending an existing
  cohesive file over creating low-content helper files, and break up bloated
  catch-all files (e.g., 500+ line managers or routers mixing distinct
  responsibilities) along clear ownership seams.
- Treat every rename or removal as a **complete semantic refactor** in the
  same change: update all source identifiers, filenames, imports, config keys,
  flags, tests, deployment files, and docs. Remove dead code, compatibility
  aliases, obsolete fallbacks, unused flags, and orphaned test files; retain
  compatibility only for an explicit active contract and isolate it inside the
  migration boundary.
- For multi-scenario changes, work in complete vertical slices verifiable
  through real interfaces; when moving responsibilities first, verify
  preserved behavior before layering new behavior on top.

## Mandatory pre-delivery audit

Before reporting any implementation or refactor complete, perform all three
passes on the full diff alongside unchanged surrounding code:

1. **Simplification pass**: check whether the code can be materially simpler
   and more linear—remove shallow wrappers, redundant feature registries,
   unnecessary supervisor/policy layers, duplicated loops, bloated functions,
   and dead branches before the user ever has to ask.
2. **Rule-compliance pass**: audit changed files against applicable language
   rules (`go.md`, `typescript.md`, `react.md`) and global invariants (no
   banned syntax such as function-local Go `var (...)`, no defensive
   fallbacks, constructor invariants intact, symmetric init/teardown, clean
   cancellation).
3. **Verification pass**: exercise changed behavior through its normal entry
   points (use the `behavior-testing` skill for tests and executable
   constraints, avoiding echo tests), run canonical format, vet, lint, static
   analysis, and test checks, and report the delivered behavior, checks run,
   and any verification gaps.
