---
name: state-and-concurrency
description: Operational persistence and controller patterns for L0-L3 consistency tiers, deterministic external unique keys, conditional writes, version tokens, Claim-First Sagas, watch indexes, and restart-safe backoff controllers.
---

# State progression and concurrency rules

Choose the lowest consistency tier that preserves the operation's required
invariant. Default to weaker, lock-free semantics; arbitrate concurrency with
durable storage primary keys, unique constraints, and atomic conditional writes
rather than in-process locks or check-then-act queries.

## Consistency tiers

| Tier | Model | Use when | Mechanism |
| --- | --- | --- | --- |
| **L0** | Immutable / idempotent | Content is immutable, append-only, or converges monotonically to one terminal state (revocation, deletion, content-addressed upload). | Content-addressed keys, append-only writes, idempotent `delete`, or monotonic status flags. No locks and no CAS. |
| **L1** | Eventual / snapshot read | Reads tolerate bounded staleness (milliseconds to seconds) without weakening a security or domain invariant. | `watch`-backed in-memory snapshots, short-TTL caches, asynchronous background cleanup, level-triggered controllers. No read locks. |
| **L2** | Last-write-wins / structural isolation | Mutable configuration, profiles, or single-owner records where unrelated fields must survive concurrent edits, yet write conflicts carry low cost. | Field-scoped `patch` and atomic field operators (`inc`, `addToSet`, `pull`) instead of whole-object `put`; split independent flows into separate keys or parent-scoped collections. Enforce a version precondition only when the caller explicitly passes one. |
| **L3** | Strict atomic transition / uniqueness | Concurrent writers can violate a security boundary, protocol requirement, or irreversible domain invariant (one-time credentials, replay-sensitive rotation, unique identifier ownership, irreversible balance/quota deduction). | Enforce atomicity at the single narrowest point via storage primitives: deterministic unique-key `create`, domain-conditional `patch`/`delete`, or single-point CAS (`resourceVersion`, `ETag`, revision) when domain predicates are unavailable. |

## Decision procedure

1. **Name the invariant first.** State the exact bad outcome if two requests run
   at the same time. When no invariant breaks, stay at L0 or L1.
2. **Check whether the write is monotonic or immutable (L0).** Content-addressed
   objects, append-only audit facts, deletions, and revocations converge
   identically under retries and concurrent execution; omit locks and CAS.
3. **Check whether reads can use a projection or snapshot (L1).** Read-heavy
   configuration, discovery metadata, and expired-record cleanup rely on
   explicit freshness bounds and validation on read rather than synchronous
   locking.
4. **Eliminate shared write points and check-then-act races (L2).** When two
   independent workflows collide because they mutate one shared container (such
   as multiple browser tabs writing into one session map), split them into
   independent keys or parent-scoped child collections and keep each record at
   L2. Prefer partial `patch` and atomic field operators over read-modify-write
   so edits to unrelated fields preserve one another.
5. **Reserve L3 for true invariants and keep it narrow.** Justify every L3
   check in a comment that names the invariant (for example, RFC one-time code
   consumption, refresh-token replay detection, or unique login identifier
   ownership). Guard only the single transition or unique insert, and handle
   the conflict explicitly according to the domain contract.

## Durable uniqueness and idempotent creation

- **Use deterministic external unique keys to arbitrate concurrent creates.**
  When an operation has natural uniqueness or idempotency semantics (client
  deduplication key, composite participant key, external event mapping, global
  external credential), derive a deterministic primary key and let durable
  `create` (`AlreadyExists`) arbitrate concurrency atomically.
- **Prohibit check-then-create and in-memory locks for uniqueness.** Do not
  deduplicate by querying (`list` / `get`) before `create` (racy and degrades
  with data size), and do not substitute in-process maps, pending promises, or
  memory mutexes for durable uniqueness constraints (lost across processes and
  restarts).
- **Submit directly on the normal path; recover from storage on conflict:**
  - **One-shot idempotent create** (client dedup, event dedup, one-time
    credentials): call `create` directly with zero pre-read; on `AlreadyExists`,
    read the persisted record and return or resume from the original result
    without allocating duplicate sequences or emitting duplicate events.
  - **High-frequency `GetOrCreate`** (stable composite mappings): allow an O(1)
    primary-key `get(key)` on the hot path; on miss, `create(key)`; on
    `AlreadyExists`, read the winning record and delete any unattached draft
    created by the losing attempt.
- **Separate releasable uniqueness into a lightweight index resource.** When a
  uniqueness constraint may later be released without deleting the main entity
  (for example, a 1:1 resource upgraded to a multi-party group), store the
  unique key on a dedicated lightweight index record instead of hardcoding it
  as the main entity's permanent name. Releasing the constraint then deletes
  only the index record.

## Domain conditional writes, state partitioning, and version tokens

- **Prefer domain conditional writes and atomic field ops over routine version
  CAS.** Express state transitions, slot claiming, and stale-pointer cleanup as
  field-level conditional `patch` / `delete` (verifying the expected domain
  field value in the same durable write). Use atomic increment (`inc`) and set
  operations (`addToSet` / `pull`) instead of reading a whole object and
  overwriting concurrent changes.
- **Guard stale-reference cleanup with the observed target.** When deleting a
  dangling pointer or placeholder that another concurrent request may have
  already replaced, include the observed target predicate in the conditional
  `delete` so the replacement is never removed.
- **Partition status from configuration writes.** Update runtime status fields
  through a dedicated status patch path when supported, without advancing
  configuration generation or clobbering spec fields.
- **Version token ownership.** Keep storage and transport version tokens
  (`resourceVersion`, `ETag`, revision) internal to the owning module—use them
  for watch/observation, idempotent event suffixes, explicit caller conflict
  detection (HTTP conditional requests), or a narrow L3 CAS only when domain
  conditional predicates cannot express the transition. Require callers to
  supply a version precondition only when the operation's contract explicitly
  demands conflict detection.

## Multi-resource and cross-module coordination

- **Scope child resources under their parent.** Store parent-owned child
  collections under the parent's scope for natural isolation and lifecycle
  cleanup instead of flattening them into a top-level collection filtered by
  labels.
- **Two-resource local writes: best-effort ordering plus reverse cleanup.**
  When a local workflow must create a primary object and a secondary index or
  payload object, clean up newly created drafts in reverse order on failure or
  conflict; absorb rare crash residue through idempotent retry or background
  cleanup.
- **Cross-module eventual consistency**: drive cross-module reactions through
  level-triggered controllers (see below) rather than accumulating
  non-idempotent deltas per event.
- **Claim-first saga for external side effects.** When a workflow must invoke
  a sibling domain or external service outside a local database transaction,
  first create a durable `pending` claim record (unique on its external key)
  and reserve capacity or lock the parent state inside one local transaction;
  run the external call outside any transaction; finalize the claim or release
  the reservation in a closing local transaction. Establishing the durable
  claim first prevents concurrent actions (such as void/cancel or parallel
  over-allocation) from racing with the external effect.
- **Explicit reversal and cancellation credentials.** Reversals, refunds,
  revocations, and cancellations require their own caller-supplied stable
  `externalId` persisted on the reversal record so retries and downstream
  recovery converge idempotently on one identity.

## Controller watches, backoff, and query completeness

*(Core declarative-flow, UTC/derived-validity, and 3-branch reconcile
principles live in `rules/design.md`; apply the concrete persistence and
runtime mechanics below when implementing controllers.)*

- **Database-side watch scoping**: scope controller watches with database-side
  predicates and global indexes that match only unfinished work. Never scan
  historical terminal records on startup and filter them in memory.
- **Restart-safe backoff without `nextAttemptTimestamp`**: do not persist
  `nextAttemptTimestamp`; derive remaining wait from real attempt count
  (`attempts`) and `lastAttemptTimestamp` so restarts honor the same backoff
  schedule. When retry state is persisted on the resource, log errors and
  return the computed delay rather than returning the error to the workqueue.
- **Separate concurrency from query completeness**: incomplete scans,
  arbitrary `limit` caps, and missing pagination loops are query-completeness
  defects rather than concurrency defects. Fix them with indexed selectors
  (`fieldSelector`, `labelSelector`) and full pagination instead of adding
  locks.
- **Distinguish stale reads from lost updates**: a read path that validates
  expiry or status on read can tolerate asynchronous cleanup (L1) even when
  the underlying state transition requires L3.

## Review checklist

- Every CAS, lock, or version precondition cites a concrete L3 invariant and is
  used only when domain conditional writes or unique-key `create` do not cover
  the guarantee.
- Uniqueness and idempotent creation use deterministic durable keys (`create` ->
  `AlreadyExists` recovery), with no `list`-then-`create` or in-memory lock
  substitutes.
- Regular CRUD updates, single-owner documents, deletions, and revocations omit
  mandatory CAS and use field-scoped `patch` / atomic field operators.
- Stale-pointer cleanup carries the observed target condition.
- Independent concurrent flows write to separate keys or parent scopes instead
  of contending on one shared mutable map.
- Every L3 conflict path defines its exact outcome (recover original result,
  reject, treat as replay, or return `409 Conflict`).
