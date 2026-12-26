---
name: documentation
description: Decide where to record durable project knowledge and write or review repository or module README.md, TESTING.md, and exceptional DESIGN.md files. Keeps source code as the authoritative design record.
---

# Documentation rules

## Code carries the design

- Source code is the authoritative design record: interfaces, types, handler
  signatures, schemas, tests, and concise declaration comments carry the
  contract directly. Do not maintain a second contract copy in Markdown.
- Never copy interface blocks, struct field tables, route tables, or schema
  definitions into `README.md` or `DESIGN.md`; link to the owning source file
  or symbol and update referring docs in the same change when contracts move.
- Skip creating a separate document when code, tests, and comments already
  express the behavior clearly.

## Caller guides (`README.md`)

- Write `README.md` for callers inside its owning repository or module:
  purpose, supported usage, minimal configuration, guarantees, failure modes,
  and concrete examples.
- Describe neighboring modules by the input, output, guarantee, or dependency
  direction the owner requires, and name the external owner of each
  cross-module guarantee.
- Update source interfaces, tests, and the owning `README.md` in the same
  change whenever caller-visible behavior or guarantees change. Shorten any
  prose now established by code or tests into a rule plus symbol reference.

## Exceptional `DESIGN.md` authoring

- Do not create `DESIGN.md` by default. Create or keep one only for durable
  high-level boundaries, cross-module trade-offs, invariants, or architectural
  rationale that source code and tests cannot express.
- Write `DESIGN.md` strictly as an **implementation-independent target-state
  specification**: state verified goals, invariants, ownership, seams,
  observable contracts, failure semantics, and adopted decisions (plus a
  rejected alternative's rationale only when it still constrains future
  choices).
- Keep `DESIGN.md` free of implementation progress, migration checklists, task
  tracking, request chronology, restated prompts, unverified diagnoses,
  unadopted proposals, and historical walkthroughs—git history and
  conversations carry process context.
- Evaluate any legacy `DESIGN.md` against current code separately: move
  executable contracts into source interfaces and tests, reconcile drift, and
  shrink or delete the document once code explains the contract.

## Placement, lifecycle, and hygiene

- Record durable knowledge with the narrowest owner that covers its scope;
  prefer updating the nearest existing document over adding a new file.
- Use a root `TESTING.md` only when stable, non-obvious testing guidance
  shared across modules needs a single home; keep check configuration with its
  executable owner and module-specific test notes with their module.
- Keep research notes, working plans, and investigation logs out of tracked
  repository files.
- **Rename or remove documents when their role changes**: if a document's
  purpose shifts, rename it and update its title and references in the same
  change; delete documents whose feature or purpose has been retired.
- Use the project's domain vocabulary and clear headings. Consolidate
  overlapping rules and prune stale claims whenever touching a document.

## Writing style

- Describe the subject, its responsibility, concrete conditions, and outcomes
  directly. Prohibited patterns below apply in all languages; rewrite matches
  as direct statements (quoted examples identifying a pattern stay verbatim).

| Prohibited pattern                                                  | Preferred expression                                                                                                                           |
| ------------------------------------------------------------------- | ---------------------------------------------------------------------------------------------------------------------------------------------- |
| `不……也不……`、`既不……也不……` / `neither X nor Y`                    | State the subject's responsibility and identify the owner of adjacent responsibilities. Example: `Ledger 保存分录；Financial 负责余额和退款。` |
| `不能把 X 视为 Y`、`不得将 X 当作 Y` / `X must not be treated as Y` | Define what X establishes and the condition that establishes Y. Example: `接收成功表示报告已保存；扣款结果通过费用记录查询。`                  |

- Maintain this table as the single global list, review prose against it
  before delivery, and add newly identified prohibited patterns here.
