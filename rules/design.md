---
trigger: always_on
description: Core architecture and feature design philosophy: standards-first reuse, deep modules, canonical core flow, unidirectional data flow, declarative state and convergence, layering, mechanism/policy separation, and design workflow.
---

# Design rules

Anchor every architecture, interface, and module decision on three questions:
**Who owns this behavior? What must callers know? When something fails or
repeats, what authoritative fact lets the system continue?**

## Standards, reuse, and total simplicity

- **Check standards and existing implementations first**: before designing a
  protocol, API, routing model, codec, concurrency loop, or build setup, check
  RFC/OS/industry standards, sibling repositories, the standard library, and
  installed dependencies. Read docs for the exact version in use—or inspect
  the implementation / reproduce behavior when docs are unclear—and reuse
  complete authoritative capabilities rather than inventing custom ones.
- **Minimize total system complexity**: judge simplicity across code,
  concepts, branches, states, execution paths, interface knowledge, and caller
  coordination. Prefer linear, direct flows over registries, supervisors, or
  speculative indirection. Before adding options, branches, or abstractions,
  consider deleting unnecessary behavior, using defaults, or fixing ownership.
- **Design from the clean target end-state; migrate in one pass**: do not let
  legacy design assumptions constrain a redesign. Reuse, deepen, reshape,
  replace, or remove modules based on required semantics and total complexity,
  deepening the existing narrowest owner before introducing a new module.
  Complete migrations in one pass without transitional shims, dual-run paths,
  or temporary compatibility layers unless an explicit active user, protocol,
  or data-lifecycle contract requires phased compatibility.

## Deep modules and remove-a-layer test

- **Deep modules maximize caller leverage**: concentrate cohesive capability,
  invariants, ordering, retries, and cleanup inside the narrowest owner behind
  a small interface. Ordinary calls return the needed result in one step
  rather than leaking internal sequencing (such as separate start and wait
  calls for synchronous callers).
- **Every public symbol needs independent contract value**: each exported
  wrapper, nested input, field, and result must carry a distinct
  caller-observable meaning, invariant, or lifecycle. If essential behavior is
  hard to exercise through an owned public interface, check whether module
  guarantees leaked to callers and reshape the interface.
- **Apply the remove-a-layer test**: imagine deleting any wrapper, layer, or
  helper. Keep it only when callers would otherwise recreate a guarantee or
  coordinate steps; delete it when guarantees still hold with less
  coordination. Keep single-caller helpers inline unless they name a stable
  domain operation or real seam.

## Canonical core flow and unidirectional data flow

- **One standard flow per feature**: give each feature one caller-facing
  entry, one documented standard path, and one authoritative execution path.
  Keep entry points thin—normalize inputs into one domain value and converge
  before shared decisions, effects, or recovery. Express variations through
  inputs and conditions; share one implementation across multiple transports
  and remove duplicate endpoints, aliases, and parallel paths.
- **Single source of truth and unidirectional flow**: give every domain fact
  one authoritative owner and one mutation path. Commands and mutation intent
  flow inward; results, snapshots, and events flow outward. Caches, indexes,
  views, and projections are replaceable downstream read models with no
  mutation authority. Accepted business records (such as order pricing and
  quantities) stay authoritative via their own snapshot rather than live
  catalog values.
- **Prohibit bidirectional sync and feedback loops**: forbid paired writers,
  mutual observers, write-back callbacks, reconciliation loops, or
  availability-based source switching across duplicated mutable state. Isolate
  inherently bidirectional external protocols in one adapter that publishes
  accepted canonical results into the domain through the owner.
- **Observer independence, event evidence, and end-to-end ownership**: each
  observer owns its reaction and re-reads authoritative facts before
  state-dependent decisions; when consumers rely on an event as evidence,
  state the fact it establishes and its ordering/freshness guarantees. Steps
  required for the originating mutation's validity stay in its authoritative
  flow. Call owners directly with explicit coordination before introducing
  orchestration abstractions. Entry points and subordinate modules must not
  infer global progress or independently recover an end-to-end invariant; the
  operation's owner also owns reversal decisions from its original record.

## Declarative design, state, and convergence

This model applies directly to ordinary synchronous HTTP handlers, in-process
services, state machines, and UIs—no Kubernetes controller, informer, or
workqueue is required.

- **Re-check loop over step-by-step orchestration**: give each resource that
  progresses over time one independent flow and one authoritative record
  holding **declared conditions** and append-only **observed facts**. Express
  progression as a pure, idempotent evaluation `(declared, facts) -> outcome /
  next actions` decoupled from I/O: `check -> satisfied ? advance own state :
  expose what is missing / trigger only the missing child flow -> return to
  check` (via an in-process re-check call, idempotent HTTP re-entry such as
  `303`, UI render, or async trigger) instead of imperative pipelines
  (`step A -> store intermediate flag -> step B -> call C`).
- **Unique facts; never persist derived verdicts**: store only irreducible
  declared intent and append-only facts—never persist evaluation verdicts,
  progress flags, cached copies of evidence, or time-based eligibility
  (`pending`, `active`, `expired`, `overdue`) that facts and timestamps
  already determine; stored verdicts drift from facts and force invalidation
  or compensation machinery. Reuse existing valid proofs or facts when they
  already satisfy policy. Keep distinct timestamps (occurrence, creation,
  cutoff, expiration) separate without inferring one from another, and keep
  module/object lifecycles (creation to teardown) separate from
  domain-resource lifecycles.
- **Defer process records and evaluate policy once**: create a process record
  only when that process actually starts (check existing facts first; spawn a
  process only when unsatisfied), and evaluate final requirements once where
  the subject is known—never create a record with partial baseline conditions
  and patch its requirements later.
- **Parent-child flow hierarchy only**: flow hierarchy mirrors the downward
  module DAG. A child flow finishes independently by publishing its own fact
  and never imports or calls parent business logic; sibling flows do not know,
  wait on, or call back each other—only a common parent observes their facts
  and re-evaluates.
- **Declarative interfaces and level-triggered convergence**: expose
  idempotent desired-state operations (re-applying identical intent converges
  as a no-op; surface convergence such as `observedGeneration` or
  `reconciling` when asynchronous without letting controllers mutate
  user-declared `spec`). Treat watches, webhooks, and notifications as
  wake-up hints rather than arithmetic truth; reconcile from authoritative
  facts in one of three branches (completed/inapplicable with zero writes,
  not-due/backoff with zero writes, or due with one domain-conditional write)
  and never write "checked" timestamps on no-op branches. Place idempotency
  keys and recovery guarantees at the boundary bearing failure or replay
  consequences.
- For L0–L3 tiers, durable unique keys, conditional writes, sagas, and
  watch/backoff controllers, apply `state-and-concurrency`.

## Layering, trust boundaries, and mechanism/policy separation

- **Strict downward DAG**: assign every module to **host, business,
  capability, or mechanism**. Module dependencies—including interfaces and
  event contracts—must form a strict directed acyclic graph (DAG) pointing
  downward (`host -> business -> capability -> mechanism`) across repos and
  within one process; directory layout does not define a layer.
- **Minimal coupling and pluggable capabilities**: minimize the knowledge,
  coordination, and mutable state shared between modules; every dependency
  must represent a real capability reached through its owner's narrow
  interface. Express optional or swappable capabilities behind clean interface
  seams so they can be composed, replaced, or omitted without coupling to
  sibling or lower-layer internals.
- **Mechanism executes specs; domain owns policy**: a mechanism enforces
  structural invariants (structure, binding, atomicity, deadlines, one-time
  consumption) on caller-supplied specifications and holds no domain imports,
  catalogs, allowlists, or domain branches. Keep shared contracts at the lower
  boundary named for the mechanism—an upper-layer term in a lower API is a
  naming defect. Lower modules take opaque values/metadata, emit mechanism
  events, and invert upward needs via callbacks, interfaces, or events; before
  adding a field or branch to a lower module, verify it is not specific to one
  upper owner.
- **Closed trust boundaries and single control parent**: trust-boundary owners
  expose closed workflows hiding internal steps; trusted server entry points
  accept client form values and derive operation, scope, requirements, and
  validity from server policy. Distinguish control relationships from ordinary
  dependencies: give each controlled module one direct parent that coordinates
  and sends intent.

## Pragmatic generalization

- **Generalize proven recurring primitives**: when a primitive recurs across
  two or more modules (calendar cycles, matchers, aggregation, pagination,
  outbound event dispatch), extract the narrowest domain-independent contract
  whose invariants and failure modes stay identical without the domain noun,
  and validate each module's allowed subset at its boundary. Keep distinct
  behavior with its owner even when code looks similar.
- **Composable orthogonal dimensions**: model orthogonal dimensions as
  separate composable fields (e.g., `period` + `groupBy`) instead of compound
  enums; prefer semantic enums over booleans when a third mode is plausible;
  persist explicit intent rather than inferring it from unrelated IDs.
- **Passive seams over speculative machinery**: reserve low-cost passive seams
  (interfaces, struct fields, unified outbound events with subscriber-side
  filtering) to avoid breaking changes; defer heavy runtime machinery
  (distributed leases, approval engines, embedded delivery gateways,
  background controllers) until a concrete caller requires it, and delegate
  human channels, approvals, and compliance workflows to external systems.

## Domain, protocol, and serialization boundaries

- **No privileged defaults**: built-in objects and omitted-input defaults take
  the exact same validation, resolution, and execution path as explicit input.
- **Protocol vs. persistence identifiers**: keep protocol identifiers distinct
  from storage IDs; never expose storage IDs as protocol defaults or perform
  ambiguous fallback lookups across both.
- **Exact specification compliance**: implement external specs as defined
  without inventing fields, states, or fallbacks; isolate explicit product
  extensions from specification behavior.
- **Minimal serialization contracts**: attach `json`, `yaml`, db, or
  validation tags only to explicit wire, persistence, or validation contracts,
  and separate protocol decoding models from verified domain results when
  their representations differ.

## Design workflow and review questions

1. **Establish behavior**: verify initiator, success conditions, caller
   outcomes, and domain vocabulary against repo evidence and specs.
2. **Choose owner and contract**: trace each flow to its domain outcome, place
   it in the narrowest owner, walk a real caller through candidate interfaces,
   and compare alternatives when guarantees or coordination differ.
3. **Define acceptance**: state implementation-independent success, rejection,
   retry, and partial-failure scenarios; capture the contract in code (use
   `documentation` for doc placement and `behavior-testing` for tests).

Before finalizing any design or change, verify:
- What observable behavior improves, and what direct evidence supports it?
- Which narrowest module can own the full capability and absorb caller steps?
- Is each state item a new fact, a replaceable view, or derivable on read?
- Under retries, dependency outages, or external success + local write
  failure, who holds truth and how does recovery converge?
- Do all related entry points, tests, and docs move together, and does an
  active contract justify every added branch, wrapper, or compatibility path?
