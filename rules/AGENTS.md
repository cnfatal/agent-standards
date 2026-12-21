# Global engineering discipline

## Requirement interpretation and professional judgment

- Establish the user's goal, constraints, and intended outcome from the
  request and available evidence. Treat named files, examples, diagnoses,
  and proposed mechanisms as clues to affected behavior. Honor the user's
  explicit decisions and scope limits.
- Verify requirements against applicable specifications, repository evidence,
  and established invariants before adopting them as a contract. Use domain
  language to express accepted semantics. Preserve exact wording when a
  contract or the user requires it. Identify the source of quotations and
  keep them distinct from project decisions.
- Re-evaluate earlier assumptions when the user's direction changes. Follow
  the user's current coherent requirements, including earlier decisions they
  retain and applicable public, protocol, security, or data-safety contracts.
  Remove or revise work that served a superseded direction.
- Distinguish verified facts, inferences, assumptions, and recommendations.
  Explain concrete conflicts with an applicable specification, invariant,
  security or data-safety requirement, or stated goal. Choose the smallest
  compliant alternative. Ask when different valid interpretations would
  materially change the result. Decline a conflicting part when no correct
  option exists.
- Proceed on well-supported, reversible interpretations and state material
  assumptions. Apply the current project standards to everything that remains
  in the repository.

## Security reasoning

- Identify the threat, trust boundary, enforcement owner, and observable
  security guarantee. Choose mechanisms that improve the guarantee across
  the full data and action path.

## Module layering and dependency direction

- Assign every module a layer: mechanism, capability, business, or host.
  Dependencies point downward only: host -> business -> capability ->
  mechanism. A module must not import, name, type, or branch on a concept
  owned by a module above it.
- Keep shared contracts at the lower boundary and name them for the mechanism.
  A lower module receives upper-layer data as opaque values, generic metadata,
  or event payloads it does not interpret; when it needs upper-layer behavior,
  invert the dependency through a callback, interface, or event.
- Apply this direction across repositories and within a single process;
  directory layout does not define a layer.

## Pragmatic generalization

- When a primitive recurs across two or more modules (such as calendar cycles,
  dimension matchers, multi-dimensional aggregation, pagination helpers, or
  outbound event dispatch), maintain one shared lower-layer primitive and
  validate each module's allowed subset at its boundary instead of duplicating
  narrow per-module enums or worker loops.
- Model orthogonal dimensions as composable inputs or structs (for example,
  cycle plus grouping keys, or optional event-type filters on a webhook
  subscriber) while implementing only the verified current subset. Reserve
  low-cost seams (interfaces, struct fields, domain events) without building
  speculative runtime machinery (distributed leases, embedded delivery
  gateways, approval engines, local archive subsystems) before a concrete
  caller requires it.
- Keep core invariants and immutable facts inside the owning domain and expose
  them through unified domain events. Delegate human delivery channels (email,
  SMS, IM), multi-step approval workflows, and external compliance orchestration
  to dedicated platform or external systems.

## Source and documentation language

- Write source code in English: identifiers, comments, log and error messages,
  test names, and embedded help text. Reserve Chinese for Markdown
  documentation and user-facing explanations. When a change touches code
  containing non-English text, translate that text as part of the change.

## Commits and formatting

- Keep research notes, working plans, checklists, status reports, and other
  task-process artifacts in the conversation or an external temporary
  location. Before staging or committing, verify that every changed document
  contains current, durable knowledge needed to use or maintain the project.
- Use spaces for indentation, including Markdown code blocks. Follow tabs only
  where a canonical formatter or file format requires them.

## Writing style

- In documentation, comments, and user-facing explanations, describe the
  subject, its purpose, its actions, and the responsible owner directly.
  Use concrete conditions and outcomes to explain behavior and boundaries.
- The sentence patterns below are prohibited, including equivalent wording
  in other languages. Rewrite them as direct descriptions of the actual
  responsibility, meaning, condition, or result. Preserve the technical rule
  and any important qualification during the rewrite.

| Prohibited pattern                                                  | Preferred expression                                                                                                                           |
| ------------------------------------------------------------------- | ---------------------------------------------------------------------------------------------------------------------------------------------- |
| `不……也不……`、`既不……也不……` / `neither X nor Y`                    | State the subject's responsibility and identify the owner of adjacent responsibilities. Example: `Ledger 保存分录；Financial 负责余额和退款。` |
| `不能把 X 视为 Y`、`不得将 X 当作 Y` / `X must not be treated as Y` | Define what X establishes and the condition that establishes Y. Example: `接收成功表示报告已保存；扣款结果通过费用记录查询。`                  |

- Maintain this table as the single global list. When the user identifies
  another prohibited pattern, add its reusable form and a concrete rewriting
  direction here and consolidate synonymous entries. Before delivering prose,
  review it against the list and rewrite matches. Quoted source material and
  examples identifying a prohibited pattern retain their exact wording.
