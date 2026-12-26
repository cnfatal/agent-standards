---
trigger: always_on
description: Core architecture and feature design philosophy, standards-first reuse, deep modules, canonical core flow, unidirectional data flow, layering, mechanism/policy separation, and design workflow.
---

# Design rules

Anchor every architecture, interface, and module decision on three questions:
**Who owns this behavior? What must callers know? When something fails or
repeats, what authoritative fact lets the system continue?**

## Standards, reuse, and total simplicity

- **Check existing standards and implementations before inventing.** Before
  designing a protocol, API, routing model, codec, concurrency loop, or build
  setup, check established RFC/OS/industry standards, sibling repositories in
  the workspace, the standard library, and installed dependencies. Read docs
  for the version in use; reuse complete authoritative behavior through its
  interface rather than inventing custom mechanisms.
- **Judge simplicity by total system complexity** across code, concepts,
  branches, states, execution paths, interface knowledge, and caller
  coordination. Prefer linear, direct flows over registries, supervisors, or
  indirection layers. Before adding configuration, branches, or abstractions,
  consider deleting unnecessary behavior, using an existing default, or fixing
  ownership.
- **Anchor on the clean target end-state.** During redesigns or refactors,
  check whether legacy design assumptions are constraining the new model.
  Retain compatibility only when an explicit user, protocol, or data-lifecycle
  contract requires it.

## Deep modules and remove-a-layer test

- Organize implementation into deep modules: each module owns a cohesive
  capability and its invariants behind the smallest practical interface. Judge
  depth by caller leverage—how much work, ordering, retry, and cleanup callers
  avoid learning or coordinating.
- Ordinary calls should return the result callers need in one step instead of
  exposing internal sequencing (such as requiring synchronous callers to start
  and separately wait for readiness).
- Give each public wrapper, nested input, field, and result an independent
  caller-observable meaning, invariant, or lifecycle. Reshape interfaces that
  expose incidental implementation structure.
- **Apply the remove-a-layer test** to every wrapper, abstraction, and helper:
  imagine deleting it. Keep it only when callers would otherwise recreate a
  guarantee or coordinate steps; delete it when all guarantees still hold with
  less coordination. Keep single-caller helpers inline unless they name a
  stable domain operation or provide a real seam.

## Canonical core flow and unidirectional data flow

- **One standard flow per feature**: give each feature one caller-facing entry,
  one documented standard path, and one authoritative execution path. Keep
  entry points thin—normalize source-specific inputs into one domain value and
  converge before shared domain decisions, effects, or recovery. Express
  variations through inputs and conditions rather than duplicate endpoints,
  compatibility aliases, or parallel CLI/HTTP paths; multiple transports share
  one implementation and contract.
- **Single source of truth and unidirectional flow**: give every domain fact
  one logical source of truth, one authoritative owner, and one mutation path.
  Commands and mutation intent flow inward to the owner; results, snapshots,
  and events flow outward. Treat caches, indexes, views, and projections as
  replaceable downstream read representations with no mutation authority.
- **Prohibit bidirectional synchronization and feedback loops**: do not use
  paired writers, mutual observers, write-back callbacks, reconciliation loops,
  or availability-based source switching to align duplicated mutable state.
  Isolate inherently bidirectional external protocols inside one adapter that
  publishes accepted canonical results into the domain through the owner.
- **Observer independence and reversal ownership**: each observer owns its own
  reaction and reads current authoritative facts when making state-dependent
  decisions; any step required for the originating mutation's validity or
  consistency belongs in that mutation's authoritative flow. The owner of an
  accepted operation also owns decisions about reversing it, based on the
  original authoritative record.

## Layering, control hierarchy, and mechanism/policy boundary

- Assign every module a layer: **mechanism, capability, business, or host**.
  Dependencies point strictly downward (`host -> business -> capability ->
  mechanism`) and stay acyclic, including interface and event contracts. Apply
  this direction across repositories and within a single process; directory
  layout does not define a layer.
- **Mechanism and policy boundary**: a reusable mechanism executes a
  caller-supplied specification and enforces its own structural invariants
  (structure, equality, binding, atomicity, deadlines, one-time consumption);
  domain modules own operation catalogs, allowlists, scopes, validity, and
  policy. A mechanism imports no domain module and branches on no domain value.
- Keep shared contracts at the lower boundary and name them for the mechanism.
  An upper-layer term in a lower module's public API is a naming defect: move
  the concept up or generalize the interface. Lower modules accept upper-layer
  data as opaque values or generic metadata, emit mechanism-level events, and
  invert upward needs via callbacks, interfaces, or events. Before adding a
  field, parameter, type, or conditional to a lower module, identify its
  concrete upper owner; if it exists only for that owner's business, keep it
  at the boundary or pass it as an opaque reference.
- Distinguish control relationships from ordinary dependencies: give each
  controlled module exactly one direct parent that owns coordination and sends
  intent through its children's interfaces.

## Pragmatic generalization

- Generalize a recurring primitive across two or more modules (such as calendar
  cycles, dimension matchers, aggregation, pagination, or outbound event
  dispatch) to the narrowest domain-independent contract whose invariants and
  failure modes stay identical when the domain noun is removed, and validate
  each module's allowed subset at its boundary. Keep distinct behavior in its
  owner even when code looks similar.
- Keep orthogonal dimensions separate and composable in inputs and models (for
  example, `period` plus `groupBy`) instead of compound enums. Prefer semantic
  enums over booleans when a third mode is plausible, and persist explicit
  intent fields rather than inferring intent from whether an unrelated ID is
  present.
- Reserve low-cost passive seams (interfaces, struct fields, unified outbound
  events with optional subscriber-side filtering) when they prevent breaking
  changes, and defer speculative runtime machinery (distributed leases,
  approval engines, embedded delivery gateways, background controllers) until
  a concrete caller requires it. Delegate human notification channels, complex
  approvals, and external compliance workflows to dedicated external systems.

## Stateful progression, time, and convergence

- **One declarative flow per resource**: give each resource that progresses
  over time one authoritative flow and record of declared conditions plus
  append-only observed facts. Children publish facts; the parent re-evaluates
  idempotently from the authoritative record on every trigger rather than
  persisting derived parent flags. Place idempotency keys and recovery
  guarantees at the boundary that bears the consequence of failure or replay.
- **Time semantics and derived validity**: keep business occurrence time,
  immutable creation time, cutoff time, and issuance/expiration time separate
  in UTC half-open intervals `[start, end)` with calendar timezone stored as
  separate configuration. Derive time-dependent eligibility (`pending`,
  `active`, `expired`, `overdue`) on read from persisted timestamps and facts;
  persist status only for explicit business actions committing an independent
  result.
- **Level-triggered convergence**: treat watch events and notifications as
  wake-up triggers rather than arithmetic truth; re-read authoritative facts
  or deduplicate by stable external key. Land every reconcile pass in one of
  three branches (completed/inapplicable with zero writes, not-due/backoff
  with zero writes, or due with one domain-conditional write); never write
  "checked" timestamps on no-op branches.
- For L0–L3 consistency tiers, durable unique keys, conditional writes, sagas,
  and watch/backoff controller mechanics, apply the `state-and-concurrency`
  skill.

## Domain, protocol, and serialization boundaries

- **No privileged defaults**: built-in objects and omitted-input defaults must
  follow the exact same validation, resolution, and execution path as
  explicitly supplied values.
- **Protocol vs. persistence identifiers**: keep protocol identifiers distinct
  from internal storage IDs. Never expose storage IDs as protocol defaults or
  perform ambiguous fallback lookups across both.
- **Exact specification compliance**: implement external specifications as
  defined without inventing fields, states, or fallbacks; isolate explicit
  product extensions and never present them as specification behavior.
- **Minimal serialization contracts**: add `json`, `yaml`, database, or
  validation tags only on types explicitly participating in that wire,
  persistence, or validation contract. Keep protocol decoding models separate
  from verified domain results when their representations differ.

## Design workflow

1. **Establish the behavior**: identify initiator, success conditions, caller
   outcomes, and domain vocabulary against repository evidence and specs.
2. **Choose owner and contract**: trace each flow to its domain outcome, place
   it in the narrowest owner, walk one real caller through viable interfaces,
   and compare alternatives when guarantees or caller coordination differ.
3. **Define acceptance and placement**: state concrete success, rejection,
   retry, and partial-failure scenarios independently of the implementation;
   capture the contract in code (`documentation` skill for README/DESIGN
   placement; `behavior-testing` skill for turning scenarios into tests).

## Review questions before finalizing a design or change

- What observable behavior does this change improve, and what direct evidence
  supports the diagnosis?
- Which narrowest module can own the complete capability, and which
  caller-coordinated steps can move inside it?
- Is each piece of state a new authoritative fact, a replaceable view, or
  something derivable from existing facts?
- Under repeated triggers, unavailable dependencies, or external success
  followed by local write failure, which owner knows the truth and how does it
  resume?
- Which related entry points, tests, and docs must move together, and which
  current contract justifies every added branch, wrapper, or compatibility
  path?
