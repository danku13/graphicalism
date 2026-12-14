# DSH conventions

Target harness: DeepSeek Harness (`dsh`), open-source agent harness from DeepSeek AI, built on a Cordis everything-is-a-plugin architecture, MIT, developer preview. [Fact: github.com/deepseek-ai/deepseek-harness; deepinfra.com/blog/deepseek-harness-review]

## What DSH gives us (verified)

| Mechanism | How we use it | Tag |
|---|---|---|
| AGENTS.md injected into every session; DSH also reads CLAUDE.md | Root file = standing orders only; `CLAUDE.md` imports it | [Fact: Habr article 2026-12-08; deepinfra review] |
| Skills in `.agents/skills/<name>/SKILL.md` (name + description visible at start, body loaded on demand) | Procedures live in skills, not AGENTS.md | [Fact: Habr article] |
| Modes: Standard, Minimal, Creator, PTC (Code Mode: one TypeScript program orchestrates several tool calls) | Standard by default; PTC for batch operations such as asset batches and snapshot sweeps | [Fact: deepinfra review] |
| Sandbox: Read Only / Workspace Write / Full | Workspace Write by default; Read Only for reviews and advisors | [Fact: deepinfra review] |
| `ctx.subagents` with six providers, including Claude Code, Codex and ACP; delegated agents start cold (`inheritsParentContext: false`); Claude Code provider supports `permissionMode: plan` | Tiered delegation in AGENTS.md | [Fact: deepinfra review] |
| Per-model settings in `settings.yaml`; model-agnostic harness | Route tiers to models in config | [Fact: deepinfra review] |
| Hook bridges that run an existing `hooks.json` | Reuse Claude Code style hooks if added | [Fact: deepinfra review] |
| Packages for todo, plan, goal, compaction, guard, jobs, schedule, workflow, team | Todo + plan on every non-trivial task; guard and compaction stay enabled | [Fact: DSH AGENTS.md package list] |

## Token economics of routing

Prices on DeepInfra as of the 2026-09-09 review, per 1M tokens: V4-Pro input $1.30, output $2.60; V4-Flash input $0.08, output $0.18. [Fact: deepinfra.com review]

- Output price ratio Pro/Flash = 2.60 / 0.18 ≈ 14.4. Input ratio = 1.30 / 0.08 = 16.25. [Estimate]
- The review states that running the outer loop on V4-Pro and delegating mechanical sub-tasks to V4-Flash changes the output bill by more than an order of magnitude. [Fact: deepinfra review; treat as an upper bound, measure in harness-eval]
- Cost of a delegation = brief tokens + re-establishing context in the worker; benefit = parent context not polluted by bulk reads. Delegate when benefit clearly exceeds cost. [Assumption]

## Conventions that replace pre-tuned Claude Code behavior

1. **Plan before edit** for non-trivial tasks (skill `plan-task`).
2. **Todo list is the source of progress**; one item in progress at a time.
3. **Gates over promises**: mechanically checkable invariants go to scripts. Report only what ran.
4. **Evidence matched to surface**: unit tests for logic, snapshots for SVG, schema validation for DSL.
5. **Three-section report**: Changes, Checks, Limits (plus L2 notes and L3 memos).
6. **Standing orders are short**; procedures are skills; rationale is notes. [Assumption: smaller standing context improves reliability on cheaper models]
7. **Tiered, flexible delegation** (T0-T3) with cold-start briefs, compact returns, verification and escalation instead of retry loops (skill `delegate-task`).
8. **Three-layer decision rights** (L1 agent, L2 agent with written justification, L3 owner) (`decision-rights.md`, skill `record-decision`).
9. **Defensive defaults**: workspace-write sandbox, read-only advisors and reviewers, no self-merge.
10. **Extension via config and skills**, not ad-hoc prompt text. Model routing is profile config, never hardcoded in AGENTS.md.

## Open items

- Exact profile config (`cordis.patch.yml`, `settings.yaml`) for per-tier models and `permissionMode`: [Gap]; create after the first local run and document in a note (L2).
- Real DSH feature coverage vs Claude Code for our workflow: see `claude-code-parity.md`.
