# Product concept

## Hypothesis statement

We believe that **developers using AI agents, content authors and marketers** experience slow, inconsistent illustration production (stock search, unpredictable raster generators, broken SVG from LLMs). If we provide a **Scene DSL + deterministic renderer + Style Kits + MCP/API**, we achieve **on-brand editable vector illustrations in seconds with point edits** [Assumption: measurable outcome to be fixed in docs/02-product/metrics.md].

## Product levels

- Magic in one click: prompt or pasted text -> scene.
- Precise control: canvas with object tree, mini-chat edits, Style Kit manager.

## Pipeline

1. Prompt + context.
2. Cheap text LLM -> Scene DSL JSON.
3. Layout + lint + auto-fix.
4. Deterministic SVG render.
5. Interactive canvas (object tree).
6. Export: SVG, PNG, Lottie / animated SVG.

## Claimed advantages vs raster generators

| Criterion | Raster generators | Graphicalism | Tag |
|---|---|---|---|
| Cost per image | GPU inference | text LLM + CPU | [Assumption] to measure in PoC |
| Brand compliance | colors drift | palette enforced by renderer | [Assumption] testable |
| Point edits | regenerate whole image | edit one object | [Assumption] core UX bet |
| Output | raster | native SVG | [Fact] by design |
| Text | typos possible | system-font typography | [Assumption] |

## Non-goals (for now)

Photorealism, 3D, free-form artistic illustration, three-quarter/front views of characters.

## Main risks

- Market already has AI-SVG tools and MCP servers (see competitors).
- Quality ceiling of a primitive/skeleton library: someone must design poses and props.
- Willingness to pay is unvalidated.
