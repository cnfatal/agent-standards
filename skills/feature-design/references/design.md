# Design rules

## Simplicity, consistency, and reuse

- Choose the simplest design that satisfies the current task, public contracts,
  and applicable protocols. Judge simplicity by total system complexity across
  code, concepts, branches, states, execution paths, interface knowledge, and
  caller coordination. Concentrate complexity in its owner when this makes
  the system and its callers simpler.
- A special case needs a concrete business rule, protocol requirement, or
  verified difference in required behavior. Before adding configuration,
  branches, or abstractions, consider removing unnecessary behavior, using an
  existing default, or correcting ownership.
- Check the repository, related implementations, standard library, and
  installed dependencies for a mechanism that can own the complete behavior.
  Read documentation for the version in use, including its options, defaults,
  examples, and limits. Consult official documentation when local material is
  insufficient. Inspect the implementation or reproduce behavior when its
  contract remains unclear.
- Reuse, deepen, reshape, replace, or remove a module based on the required
  semantics and total complexity. Reuse a complete authoritative behavior
  through its interface. Introduce a module when existing modules have a
  concrete capability or ownership gap.

## Natural generalization

- Generalize a required mechanism to the narrowest domain-independent contract
  supported by its actual semantics. If removing the triggering domain noun
  leaves the operation, invariants, and failure modes unchanged, place the
  mechanism in a reusable module. Keep domain-specific meaning, policy, and
  orchestration with their respective owners.
- Share a module when the behavior has the same meaning, invariants, failure
  modes, and reasons to change. Keep distinct behavior in its respective owner
  even when the code is similar.
- Limit generalization to the operations, guarantees, adapters, and runtime
  branches that current behavior requires. A well-understood near-term
  direction can justify low-cost passive structure when it avoids a likely
  breaking interface change. Runtime paths and states require a current use.
- Keep orthogonal dimensions separate and composable in inputs and models (for
  example, `period` plus `groupBy`, or a shared `Cycle` primitive plus
  per-module allowlist validation) instead of welding two concepts into a
  narrow compound enum (such as `monthly-org`). Prefer semantic enums over
  booleans when a third mode is plausible, and persist explicit routing or
  policy fields instead of inferring intent from whether an unrelated ID is
  present.
- Distinguish a low-cost seam from speculative machinery: keep a passive seam
  (interface hook, struct wrapper, or event contract) when it adds only a few
  lines and prevents a breaking change; defer persistent collections, complex
  state machines, background controllers, or channel gateways until a concrete
  caller needs them.
- Keep core invariants and immutable facts inside the owning domain and expose
  changes through one unified outbound event mechanism with optional
  subscriber-side event-type filtering. Delegate human notification channels
  (email, SMS, IM), complex approval workflows, and external compliance
  processing to dedicated external hubs.

## Mechanism and policy boundary

- A reusable mechanism executes a caller-supplied specification. The domain
  defines the operation, scope, required proof, freshness, validity, and
  one-time behavior and supplies them as input.
- Keep operation names, scopes, and purpose classifications opaque to the
  mechanism. The domain defines and normalizes their meaning. The mechanism
  enforces its own invariants, including structure, equality, binding,
  atomicity, deadlines, and one-time consumption.
- Keep domain catalogs, operation registries, allowlists, and known-use tables
  in their owning domain. The mechanism receives the needed keys from callers.
- A mechanism imports no domain module and branches on no domain value. The
  caller validates domain rules before the call, or injects an explicit port for
  a capability the mechanism needs.
- Trusted server-side entry points map routes and commands to the specification.
  Accept form values from the client and derive operation, scope, requirements,
  and validity from server-owned policy.
- Parameterized behavior follows one execution path. Express new uses of that
  behavior through values for allowed methods, freshness, validity, one-time
  consumption, and scope.
- The protocol adapter owns protocol fields and enumerations. It interprets
  the protocol and publishes its accepted domain result.

## Module shape

- Organize implementation into deep modules: each module owns a cohesive
  capability and its invariants behind the smallest practical interface.
  Judge depth by how much behavior callers get for what they need to learn.
- Hide required internal steps, ordering, and mechanisms that callers do not
  need to use the module correctly. Expose stable domain results and metadata
  when callers need them to decide what to do next. Keep raw adapter or
  protocol details with their owners.
- Minimize the knowledge, coordination, and mutable state shared between
  modules. Each dependency must represent a real capability reached through
  its owner's interface.
- Give each public wrapper, nested input, field, and result an independent
  caller-observable meaning, invariant, or lifecycle. Reshape the interface
  when it exposes incidental implementation structure. Expose caller-owned
  domain semantics or an opaque value whose interpretation belongs to the
  provider.
- Implement genuinely local behavior at its owner. Keep a small helper with
  one caller inline unless it names a stable domain operation, provides a
  useful seam, or materially clarifies the caller. Extract shared behavior
  when it removes duplicated decisions or coordination.
- Test the value of a layer by imagining its removal. If callers would have
  to recreate a guarantee or coordinate steps, keep that responsibility
  together behind the owning interface. If the layer can disappear and all
  caller guarantees still hold with less coordination, remove it.

## Authority, ownership, and dependency direction

- Give each capability one authoritative interface and owner. Define the
  decisions, state, and guarantees each module owns. Route changes through the
  interface of the module that owns the affected state.
- Place each guarantee with the narrowest module that can own it completely so
  every caller receives it without reproducing its implementation.
- Keep the module dependency graph acyclic, including dependencies on
  interfaces and event contracts. Multiple callers may use a shared capability
  through its owner's interface. The owner decides and executes the operation
  under that capability's contract.
- Give every module a layer: mechanism, capability, business, or host.
  Dependencies point downward only: host -> business -> capability -> mechanism.
  A lower module exposes a generic capability, emits mechanism-level events,
  and receives upper-layer data as opaque values or generic metadata; upper
  modules map mechanism events to business events and invert upward needs via
  callbacks, interfaces, or events. An upper-layer term in a lower module's
  public API is a naming defect: move the concept up or generalize the
  interface. Before adding a field, parameter, type, or conditional to a lower
  module, identify the concrete upper owner; if it exists only for that owner's
  business, keep it at the boundary or pass it as an opaque reference.
  Example: a terminal component owns the PTY, attach clients, input, output,
  resize, and screen state; the upper layer supplies the command and owns the
  caller identity and lifecycle.
- In cross-module designs, identify control relationships separately from
  other dependencies. Give each controlled module exactly one direct parent.
  That parent owns the decisions and state needed to coordinate its children
  and sends intent through their interfaces. Each child owns its execution and
  state.
- Keep mechanics, invariants, and policy with their owners. Callers express
  intent through those interfaces.
- The owner of an accepted operation also owns decisions about reversing it.
  Use the original authoritative record to determine the scope and
  prerequisites of the reversal. Delegate downstream actions through the
  interfaces of their owners.

## Security ownership

- The trust boundary owner provides a closed workflow and hides its internal
  steps. Add wrappers, prerequisites, or delegation when they materially
  improve the end-to-end guarantee. Use external references when they have
  independent ownership and a lifecycle the workflow needs.
- Give shared authorization policy one authoritative owner. Enforce it in
  the protected operation before the effect, so every entry path receives
  the guarantee. Verify the guarantee through observable behavior and
  document what callers can rely on.

## One declarative flow per resource

- Identify a flow by its domain outcome and the guarantees it owns. Give each
  resource that progresses over time one flow and an authoritative record of
  its declared conditions and observed facts.
- Evaluate the required conditions against the observed facts. The owner
  uses that evaluation to advance, wait, reject, or finish through the same
  flow.
- A parent flow declares the conditions its children satisfy. Each child
  owns its execution and publishes the resulting fact. A child fact triggers
  the parent's own evaluation.
- Facts are append-only and owned by the flow that produces them. A parent's
  evaluation stays derived and is not persisted.
- Re-evaluate idempotently from the authoritative record on every trigger.
  With the same facts and conditions, repeated or concurrent triggers
  preserve the outcome and the contract for effects.

## Canonical core flow

- Give each feature one caller-facing entry, one documented standard usage
  path, and one authoritative execution path. Merge equivalent cases before
  they reach a shared domain decision, effect, or recovery. Express variations
  within the same contract through the flow's inputs and conditions. Remove
  compatibility aliases, duplicate endpoints, parallel CLI or HTTP paths, and
  secondary wrappers that reproduce the same outcome; a distinct entry
  requires a distinct caller, authority boundary, lifecycle, or observable
  contract. When a protocol requires several transports, such as HTTP and
  stdio, expose the same feature through one shared implementation and one
  contract.
- Keep entry points thin. Perform only source-specific adaptation before
  normalizing equivalent inputs into one domain value and converging on the
  authoritative path. Adapt presentation only after receiving its domain
  result.
- Give every domain fact one logical source of truth, one authoritative owner,
  and one mutation path. The same logical fact can have several physical
  representations. Route every command and mutation intent through the owner's
  interface.
- After establishing an accepted state transition, let the authoritative owner
  expose the resulting domain fact through its result and, when independent
  downstream owners need to react, through an owned notification or event
  interface. Use a shared subscription mechanism to distribute a change to
  independent observers when needed. Subscribers select the changes that wake
  their own flows.
- When a notification triggers re-evaluation, the observer reads the relevant
  current fact through its owner's interface before making a decision that
  depends on current state. When consumers rely on an event as evidence,
  specify what fact it establishes and the ordering or freshness guarantees
  they need.
- Keep data flow unidirectional. Commands and mutation intent flow toward the
  authoritative owner. Results, snapshots, and events flow outward. Treat
  caches, indexes, views, projections, and replicas as replaceable downstream
  representations. They may serve reads under an explicit freshness and
  consistency contract. Route requested changes to the owner as commands so
  derived representations have no mutation authority.
- Each observer owns its reaction and recovery. It may refresh its own
  projection or act on a fact it owns. Its result is independent of other
  observers' processing. Any action required for the originating mutation's
  validity, result, consistency, or success belongs in that mutation's
  authoritative flow.
- Bidirectional state synchronization and feedback loops between modules are
  prohibited. Do not use paired writers, mutual observers, write-back callbacks,
  reconciliation loops, last-writer-wins behavior, or availability-based source
  switching to align duplicated mutable representations. Remove the duplicated
  authority and converge through the owning interface.
- When an external protocol requires changes to travel in multiple directions,
  isolate it in one adapter that owns its mapping, ordering, conflict, and
  failure semantics. The adapter publishes its accepted canonical result into
  the domain through the authoritative owner.
- Call the owner directly for a simple operation. Express coordination in
  ordinary, explicit code that evaluates conditions and delegates complete
  operations to child modules. Introduce a general-purpose orchestration
  abstraction only when the required semantics need it.
- Add a feature to the narrowest owner of its semantics. Deepen the existing
  module when it already owns the operation.
- Give the module that owns an end-to-end invariant responsibility for its
  complete failure and consistency semantics. Entry points and subordinate
  modules must not infer global progress and independently recover the flow.

## Time semantics and derived validity

- Model distinct timestamps separately: business occurrence time, immutable
  record creation time, cutoff time, and issuance or expiration time. Use each
  for its defined role; never infer one from another or retroactively rewrite
  closed periods using business-window timestamps.
- Derive time-dependent eligibility (pending, active, expired, overdue) on read
  from persisted timestamps and facts. Persist lifecycle status only for
  explicit business actions that commit an independent result.
- Represent instants in UTC with consistent precision and half-open intervals
  `[start, end)`. Keep calendar timezone configuration separate from UTC
  instants so scheduling, deduplication, and queries stay independent of
  process timezone.

## Level-triggered asynchronous controllers

- Scope controller watches with database-side predicates and global indexes
  that match only unfinished work. Never scan historical terminal records on
  startup and filter them in memory.
- Treat watch events and notifications as wake-up triggers rather than
  arithmetic truth. On each trigger, re-read authoritative facts or deduplicate
  by a stable external key instead of applying non-idempotent incremental
  deltas.
- Every reconcile call must land in exactly one of three branches:
  1. Completed or inapplicable: perform zero writes and return zero requeue.
  2. Not yet due or backoff active: perform zero writes and return the
     remaining wait duration.
  3. Due: execute the domain action once with a single domain-conditional
     write and return either completion or the next wait.
- Never write "checked" timestamps or status markers in inapplicable or not-due
  branches, as doing so creates self-triggering watch loops.
- Do not persist `nextAttemptTimestamp`; derive remaining wait from real
  attempt count (`attempts`) and `lastAttemptTimestamp` so restarts honor the
  same backoff schedule. When retry state is persisted on the resource, log
  errors and return the computed delay rather than returning the error to the
  workqueue.

## Domain and protocol semantics

- Model built-in, default, and externally supplied values as ordinary domain
  values. Built-in objects and omitted-input defaults must follow the same
  validation, resolution, and execution path as explicitly supplied objects.
- Keep protocol identifiers distinct from persistence identifiers. Store IDs
  may represent internal entity relationships, but must not be accepted as
  protocol identifiers or exposed as protocol defaults. Never make one value
  ambiguous by trying an internal-ID lookup and then a protocol-identifier
  lookup.
- When implementing a specification, follow its defined semantics exactly. Do
  not infer or invent identifiers, fields, states, lifecycle rules, fallback
  behavior, or operations that the specification does not define. Add
  non-standard behavior only when an explicit product requirement defines it
  as an extension, and never present an extension as specification behavior.

## Serialization contracts

- Add `json`, `yaml`, database, validation, or similar struct tags only when
  the type is explicitly part of that wire, persistence, or validation
  contract. Types used only as domain results, runtime state, or internal
  coordination must not carry speculative tags for possible future use.
- Keep protocol decoding models separate from verified domain results when
  their representations differ. A protocol claims structure may carry the
  field tags needed for decoding. A result type that exposes those claims
  needs its own wire contract to carry serialization tags.
