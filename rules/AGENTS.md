# Global engineering discipline

## Companion rules and specialized skills

- **Always-on design and coding rules**: `design.md` and `coding.md` (sibling
  files in `rules/`) govern every design, review, and implementation task;
  read them directly when the current tool has not injected them.
- **Language and framework stacks**: when touching Go, TypeScript, or React
  code, read and follow the sibling rule file (`go.md`, `typescript.md`,
  `react.md`) whenever it is not already active.
- **Specialized workflow skills** (apply whenever a task falls in scope):
  - `state-and-concurrency`: L0–L3 consistency tiers, durable unique keys,
    conditional writes, version tokens, Claim-First Sagas, watch indexes, and
    backoff controllers.
  - `behavior-testing`: behavioral test design, independent semantic oracles,
    executable constraints, anti-echo-tests, and regression reproduction.
  - `documentation`: deciding where durable knowledge belongs and authoring or
    reviewing `README.md`, `TESTING.md`, and exceptional `DESIGN.md` files.

## Capturing candidate rules

- When the user states a reusable cross-project constraint or corrects the
  same mistake a second time without asking for an immediate rule edit, append
  one concise entry (date, trigger, proposed rule, suggested target) to
  `drafts/candidate-rules.md` (sibling to `rules/` in `agent-standards`) and
  note it in one line at the end of the reply.
- Consolidate `drafts/candidate-rules.md` into `rules/` or `skills/` when the
  user asks to curate it, keeping unrelated task flows focused.

## Requirement interpretation and professional judgment

- Establish the user's goal, constraints, and intended outcome from repository
  evidence and applicable specifications before adopting requirements as a
  contract. Treat named files, examples, diagnoses, analogies, and proposed
  mechanisms as clues; resolve ambiguous terms or analogies with concrete
  scenarios. Preserve exact wording when required and keep quotations
  distinct from project decisions.
- Re-evaluate earlier assumptions whenever the user's direction changes;
  remove or revise work serving superseded directions while honoring retained
  decisions and active public, protocol, security, or data-safety contracts.
- Distinguish verified facts, inferences, assumptions, and recommendations.
  State concrete conflicts with specs, invariants, or safety rules and propose
  the smallest compliant alternative; ask when valid interpretations
  materially change the outcome, decline conflicting parts when no compliant
  option exists, and state material assumptions when proceeding.

## Security reasoning

- Identify the threat, trust boundary, enforcement owner, and observable
  security guarantee before choosing a mechanism; choose mechanisms that
  strengthen the guarantee across the full data and action path.
- Keep shared authorization policy with one authoritative owner and enforce it
  inside the protected operation before any effect so every entry path
  receives the guarantee.

## Language, commits, and formatting

- Write source code in English (identifiers, comments, logs, errors, test
  names, embedded help) and translate touched non-English code text. Reserve
  Chinese for Markdown documentation and user-facing explanations.
- Keep research notes, working plans, checklists, and status reports out of
  tracked repository files. Before committing, verify every changed document
  holds current, durable knowledge.
- Use spaces for indentation, including Markdown code blocks; follow tabs only
  where a canonical formatter or file format requires them.
