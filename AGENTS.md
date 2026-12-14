# AGENTS.md

Graphicalism: Illustration-as-Code engine (LLM writes Scene DSL, engine renders SVG). Harness-first target: DeepSeek Harness (`dsh`); any AGENTS.md-aware agent works.
Standing orders only, short, each links its home. Procedures live in `.agents/skills/`, rationale in `.agents/notes/`.

## Read first

- Concept: `docs/00-vision/product-concept.md`. Architecture: `docs/03-architecture/architecture.md`. DSL: `docs/03-architecture/scene-dsl.md`.
- Conventions: `docs/04-agentic-dev/dsh-conventions.md`. Decision rights: `docs/04-agentic-dev/decision-rights.md`.

## Product invariants

- **LLM writes semantics, engine writes geometry.** Runtime LLM output is Scene DSL JSON validated by `spec/scene.schema.json`, never SVG paths. (ADR-0001)
- **Determinism.** Same DSL + Style Kit + seed = byte-identical SVG; guard with snapshot tests.
- **Pipeline order.** plan -> layout -> lint -> render. Never bypass the linter.
- **Edits address object ids.** Never regenerate a whole scene to change one object.

## Decision rights (3 layers)

Classify every decision before acting. When unsure, treat it as one layer higher.

| Layer | Scope | Agent behavior |
|---|---|---|
| L1 Applied | Implementation inside agreed design: naming, local refactors, test layout, bug fixes, formatting, choice among equivalent options inside an approved stack, assets within a Style Kit | Decide and act. Commit message is the record. |
| L2 Reversible, adequate cost | Choices undone by one PR revert or a small contained change (target: under 1 working day [Assumption]) with no public contract change, no money, no data/security impact: algorithm or data structure inside a module, internal module boundaries, additive optional DSL field, dev-only dependency | Agent justifies, records and decides alone: write a decision note (`.agents/notes/`, template `_template.md`) with options, choice, reasons, reversal plan, revisit trigger; link it in the PR; then proceed. |
| L3 Owner | Architecture, product (scope, segments, positioning, pricing, UX concept), strategy, licensing, breaking changes to DSL or MCP signatures, security/privacy, runtime dependencies, spending money or accounts, irreversible actions (force push, deletes, publishing releases/packages, repo visibility, secrets) | Agent prepares a decision memo (2-3 options, recommendation, risks, cost of reversal), marks `status: needs-owner`, continues unblocked work, and does not implement the choice until the owner decides. |

Rules: the owner can reclassify any decision; record the reclassification in notes. Anything touching a product invariant is L3. Skill: `record-decision`.

## Working loop (every task)

1. **Orient.** Read linked docs and the nearest tests; state acceptance criteria in 3 lines.
2. **Classify** open decisions by layer (above).
3. **Plan.** Non-trivial task (more than 2 files or any schema/API change): write a plan and a `todo_write` list before editing. Ask the owner only for L3 questions.
4. **Test first** for schema, linter and renderer behavior.
5. **Smallest change** that satisfies the criteria; no speculative abstractions (need a current owner and consumer).
6. **Verify** with the gates below and report real results.
7. **Report** in three sections: Changes, Checks, Limits. List L2 notes created and L3 memos pending.

## Delegation and token economy

The parent session replays its context every turn, so keep it lean and push bulk work down. Use the cheapest tier that can do the job; routing is flexible, not fixed.

| Tier | Use for | Model class | Return format |
|---|---|---|---|
| T0 Inline | 1-3 small steps, or work that needs the parent's full context | Parent model | n/a |
| T1 Cheap worker | Wide code search, file triage, test-failure summaries, bulk asset or fixture drafts, doc tagging, mechanical edits with a clear check | Fast low-cost model | Max 15 lines: findings, file paths, evidence, what was not checked |
| T2 Strong advisor | Hard design trade-offs, tricky review, risk analysis (feeds L2 notes and L3 memos) | Strongest available model, read-only or plan mode, no write access | Decision-ready memo, 1 page |
| T3 External agent | Work where another agent (Claude Code, Codex, ACP agent) is clearly better | Per profile config | Same as T1 or T2 |

Rules:
- **Delegate when saved parent context exceeds brief cost.** Rough test: expected output of the work in tokens (reads, searches, logs) must clearly exceed the brief you write; a delegation is a cold start and re-pays context in the sub-agent. [Assumption: no fixed threshold, measure in harness-eval]
- **Cold-start brief:** goal, files, constraints, acceptance check, report format, what to skip. No hidden context assumed.
- **Parallelize only independent tasks**; at most 3 parallel workers [Assumption]. No recursive delegation beyond one level.
- **Escalate, do not loop:** if a T1 worker fails its check twice, escalate to a stronger tier or take the task inline.
- **Verify before trusting:** re-run the acceptance check yourself on anything a worker changed; treat claims as untrusted until checked.
- **Read-only by default** for workers; write access only for scoped mechanical edits in named paths.
- **Model routing lives in profile config** (per-role model settings), never in prose commands; do not hardcode model names in this file.
- **Log delegations** in the report: tier, task, outcome, and tokens when the harness reports them.
- Skill: `delegate-task`.

## Gates (run before reporting done)

- `pnpm test`, `pnpm lint`, `pnpm validate:spec`, `pnpm snapshot:check` (create with the first code; until then the gate is the doc tag check in `docs/04-agentic-dev/definition-of-done.md`).
- Match evidence to the surface: unit tests for logic, snapshots for SVG, schema validation for DSL examples.
- Wire every mechanically checkable invariant into an executed gate, not into prose.

## Truthfulness

- Every quantitative claim in docs: `[Fact]` (source), `[Estimate]` (formula), `[Assumption]`, `[Gap]`. No invented numbers.
- Report failed or skipped checks explicitly; never claim a check you did not run.

## Safety and scope

- Default sandbox: workspace-write; read-only for reviews. Never commit secrets or generated binaries. Do not merge your own PR.
- Public contracts (DSL schema, MCP tool signatures) are pre-stable: change every consumer in the same PR; breaking changes are L3 and go in `docs/upgrade-guide.md`.

## Skills (load by name)

`plan-task`, `delegate-task`, `record-decision`, `write-scene-dsl`, `add-asset`, `review-change`, `tag-claims` in `.agents/skills/`.
