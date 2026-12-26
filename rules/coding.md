---
trigger: always_on
description: Everyday coding discipline covering reuse-first implementation, no defensive programming, root-cause fixes, lifecycle and cancellation ownership, naming, linked refactors, and mandatory pre-delivery simplification audit.
---

# Coding rules

Apply these rules on every code change, bug fix, refactor, and review,
alongside `design.md` and applicable language/framework rules.

## Trace and reuse before editing

- Start from a real caller entry point and trace to the domain result. Read
  owning interfaces, tests, and caller `README.md` to inventory affected
  declarations, call paths, adapters, tests, and docs—and refresh that
  inventory whenever reshaping an interface.
- **Reuse existing capabilities before hand-rolling**: prefer standard
  libraries, installed dependencies, and sibling-repo patterns over custom
  HTTP/OIDC clients, backoff loops, goroutine lifecycle loops (use structured
  concurrency such as `errgroup`), wire codecs, or build files (`Dockerfile`,
  `Makefile`). Before adding a new path or substantial custom logic, identify
  the active contract or reproduced failure and the concrete capability gap in
  existing mechanisms.
- Trace bug symptoms via reproduction or direct evidence to where the
  guarantee fails and fix the owner; settle any newly surfaced contract
  decision under `design.md` before coding.

## Validation, seams, and no defensive programming

- **No defensive programming inside the domain**: validate each domain rule
  once at the boundary that establishes the value; downstream code trusts
  established invariants. Let programmer errors and impossible internal states
  fail at their natural use point and fix the violating owner.
- **No speculative protection**: prohibit speculative nil checks, input
  normalization, arbitrary limits, copies, silent fallbacks, guessed retries,
  or pre-validation duplicating clear standard-library errors. Add protective
  handling only for an explicit public/protocol/security contract or a
  reproduced failure; keep one path for rare failures when callers can retry
  or existing mechanisms bound the impact.
- **External seams and configuration normalization**: adapters validate only
  their own structure, protocol, and security rules and map to domain inputs
  so wire types stay at the seam. Validate external configuration with a
  schema at entry (rejecting unknown keys and invalid types) and derive one
  typed result rather than hand-coding conditional spreads; separate reading,
  validation, normalization, and runtime assembly.

## Root-cause fixes, lifecycle, and cancellation ownership

- **Fix the root cause, never the symptom**: forbid guessed retry counts,
  polling, sleeps, timing margins, magic thresholds, or reproduction-only
  branches. Every synchronization, retry, or fallback must cite its invariant,
  public contract, or protocol guarantee in a comment and hold under the
  scheduling and buffering allowed by its dependencies; narrow the capability
  or redesign the seam when a dependency lacks the required guarantee.
- **Constructor invariants**: validate and fix required identities and
  configuration (e.g., local host, mandatory dependencies) at construction
  rather than mutating missing fields lazily at runtime.
- **Symmetric lifecycle ownership**: the scope or module that initializes,
  opens, or allocates a resource owns its teardown in reverse dependency
  order, cleans up partial initialization on error, and makes teardown
  idempotent; never leak partial init or teardown flags to callers. Borrowed
  dependencies are closed only by their original creator and must not escape
  the owner's scope.
- **Clean cancellation propagation**: blocking I/O, loops, and workers inside
  structured concurrency must respond directly to context cancellation; never
  patch unresponsive routines with redundant `defer cancel()` calls or extra
  watchdog goroutines.

## Naming, organization, and linked refactors

- **One term per concept**: name files, packages, config keys, commands,
  types, and docs for their current owned concept across code, config, tests,
  and docs; keep protocol, persistence, and mechanism vocabulary inside its
  owning adapter.
- **Layered type and role naming**: name domain results by domain concept
  (`Organization`), domain inputs `<Op>Input`, optional controls `<Op>Options`,
  differing wire types `Request`/`Response`, and persistence types by package
  qualification (`store.User`). Name variables and parameters by local role
  (`old`, `current`, `target`, `result`, `existing`) rather than repeating
  explicit types; keep meaningful parameter names and contract comments on
  interface methods.
- **Cohesive files**: organize files around cohesive domain behavior—extend
  existing cohesive files instead of creating low-content helper files, and
  split bloated catch-all files (500+ line managers/routers mixing distinct
  responsibilities) along clear ownership seams.
- **Complete semantic refactors and one-pass migrations**: update all
  identifiers, filenames, imports, config keys, flags, tests, deployment
  files, and docs in the same change for every rename, removal, or migration.
  Complete migrations in one pass—delete dead code, transitional shims,
  dual-run fallbacks, aliases, unused flags, and orphaned tests; keep
  compatibility only inside an explicit migration boundary required by an
  active contract. Work multi-scenario changes in verifiable vertical slices,
  verifying preserved behavior after prerequisite refactors before layering
  new behavior.

## Mandatory pre-delivery audit

Before reporting any implementation or refactor complete, run three passes
over the full diff alongside unchanged surrounding code:

1. **Simplification pass**: make the flow as linear and small as possible—
   remove shallow wrappers, redundant registries, unnecessary
   supervisors/layers, duplicated loops, bloated functions, and dead branches
   without waiting to be asked.
2. **Rule-compliance pass**: audit changed files against applicable language
   rules (`go.md`, `typescript.md`, `react.md`) and global invariants (no
   defensive fallbacks, constructor invariants intact, symmetric init/teardown,
   clean cancellation, doc/test/name alignment).
3. **Verification pass**: exercise changed behavior through normal entry
   points (using `behavior-testing` for tests and executable constraints,
   avoiding echo tests), run canonical format, vet, lint, static analysis, and
   test checks, and report delivered behavior, checks run, and any gaps.
