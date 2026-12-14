# Graphicalism

> Illustration-as-Code: deterministic, editable, brand-safe vector illustrations for humans and AI agents.

Status: **concept / discovery (Phase 0)**. No production code yet. All numbers in `docs/` are tagged `[Fact]`, `[Estimate]`, `[Assumption]` or `[Gap]`.

## Idea

Raster generators (Midjourney, Flux, GPT-Image) give unpredictable text, drifting brand colors and no way to fix a single detail. Graphicalism takes a different route:

1. A cheap text LLM writes only a semantic **Scene DSL** (JSON): who, where, which pose, which prop, which caption.
2. A deterministic **engine** (layout + skeleton + style kit) renders clean SVG.
3. A **linter** checks geometry (collisions, text overflow, canvas bounds) and auto-fixes before the user sees the result.
4. Output is an object tree, so any element can be edited by mouse, by mini-chat or by an agent via **MCP/API**.

Exports: SVG, PNG, Lottie / animated SVG (later phase).

## Target niches (hypotheses, not validated)

| Niche | Job to be done | Status |
|---|---|---|
| Agent illustrator (MCP/API) | Agents in Claude Code / Cursor insert on-brand SVG into landing pages, docs, decks | Hypothesis H1 |
| Editorial and educational graphics | Authors visualize a paragraph in seconds, then tweak details | Hypothesis H2 |
| Programmatic creative | Hundreds of banners/cards adapted to text length and brand kit | Hypothesis H3 |

## Key differentiator (to be proven)

Not "AI that draws SVG" (that market already exists: see `docs/01-analytics/competitors.md`), but **deterministic object tree + Style Kit + point edits + agent-native contract**.

## Repository map

| Path | Purpose |
|---|---|
| `docs/00-vision/` | Product concept, positioning |
| `docs/01-analytics/` | Competitors, open-source references, hypotheses, data gaps |
| `docs/02-product/` | Personas/JTBD, metrics, validation plan, roadmap |
| `docs/03-architecture/` | Architecture, Scene DSL, MCP tools, ADRs |
| `docs/04-agentic-dev/` | How agents work in this repo, definition of done, prompts |
| `spec/` | Machine-readable specs (JSON Schema) |
| `AGENTS.md`, `SKILL.md` | Entry points for coding agents |

## Roadmap (summary)

Phase 0 Discovery -> Phase 1 Core library + 1 style -> Phase 2 MCP server (open source) -> Phase 3 Web canvas editor -> Phase 4 MVP definition. Details: `docs/02-product/roadmap.md`.

## Contributing

See `CONTRIBUTING.md` and `AGENTS.md`. License: MIT.

---

## RU: коротко

Graphicalism - движок "иллюстрация как код". LLM пишет только JSON-сцену (Scene DSL), детерминированный движок рисует SVG, линтер проверяет геометрию, результат - дерево объектов, редактируемое мышью, чатом или агентом через MCP. Проект на стадии концепции; все цифры в документации размечены как Fact / Estimate / Assumption / Gap.
