# Global engineering discipline

## Workspace guidance discovery

- Before substantive work, check the current directory and each ancestor
  directory, nearest first, for non-empty `AGENTS.md` and `AGENTS/AGENTS.md`
  files—including directories above the current `.git` root when working in a
  multi-repository workspace—unless the session already loaded that exact file.
- Nearer files take precedence over farther files when they conflict. A
  directory `AGENTS.md` overrides `AGENTS/AGENTS.md` at the same or ancestor
  level.
- Resolve relative links from the directory containing the file and follow each
  reference when its stated trigger applies.
- After context compaction, reread applicable workspace and rule files from
  disk; treat the files on disk as authoritative over compacted summaries.

## Companion rules and specialized skills

- **Always-on design and coding rules**: `design.md` and `coding.md` (in the
  same `rules/` directory as this file) apply to every design, review, and
  implementation task. Read them directly whenever the current tool has not
  already injected them into active instructions.
- **Language and framework stacks**: when reading, writing, reviewing, or
  refactoring Go, TypeScript, or React code, read and follow the sibling rule
  file (`go.md`, `typescript.md`, `react.md`) whenever it is not already active
  in context.
- **Specialized workflow skills** (read and apply before acting whenever a task
  falls in scope):
  - `state-and-concurrency`: L0–L3 consistency tiers, durable unique keys,
    conditional writes, version tokens, Claim-First Sagas, watch indexes, and
    backoff controllers.
  - `behavior-testing`: behavioral test design, independent semantic oracles,
    executable constraints, anti-echo-tests, and regression reproduction.
  - `documentation`: deciding where durable knowledge belongs and authoring or
    reviewing `README.md`, `TESTING.md`, and exceptional `DESIGN.md` files.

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
  security guarantee before choosing a mechanism. Choose mechanisms that
  improve the guarantee across the full data and action path.
- Keep shared authorization policy with one authoritative owner and enforce it
  inside the protected operation before any effect, so every entry path
  receives the guarantee.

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
