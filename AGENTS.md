# AGENTS.md

Instructions for any coding agent (Claude Code, Cursor, Codex, or a shell-driven agent) working in this repo.

## Principles

1. **LLM writes semantics, engine writes geometry.** Never generate final SVG paths from an LLM at runtime. LLM output is Scene DSL JSON validated against `spec/scene.schema.json`.
2. **Determinism.** Same DSL + same Style Kit + same seed = byte-identical SVG.
3. **Plan -> Layout -> Lint -> Render.** Do not skip the linter.
4. **Epistemic tags.** Every quantitative claim in docs is `[Fact]`, `[Estimate]` (with formula), `[Assumption]` or `[Gap]`. No invented numbers.
5. **Small steps.** One task = one PR, one ADR if architecture changes.

## Planned stack (to confirm via ADR-0002)

TypeScript, SVG.js, Rough.js (sketch style), Yoga or ELK for layout, JSON Schema + Ajv for validation, Vitest for tests.

## Commands (fill in when code appears)

- install: `pnpm install`
- test: `pnpm test`
- lint: `pnpm lint`
- validate DSL examples: `pnpm validate:spec`

## Definition of Done

See `docs/04-agentic-dev/definition-of-done.md`.

## Where to read first

1. `docs/00-vision/product-concept.md`
2. `docs/03-architecture/architecture.md`
3. `docs/03-architecture/scene-dsl.md`
4. `docs/04-agentic-dev/workflow.md`

## Do not

- Do not add dependencies without an ADR.
- Do not commit generated binaries or API keys.
- Do not state market numbers without a source or a tag.
