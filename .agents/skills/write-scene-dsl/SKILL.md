---
name: write-scene-dsl
description: Use when creating or editing Scene DSL JSON, examples, fixtures or prompts that make an LLM emit Scene DSL.
---
# Write Scene DSL

1. Semantics only: actors, poses, emotions, props, captions, relations. No coordinates, no raw SVG.
2. Stable unique `id` for every object; edits refer to ids.
3. Use only assets, poses and palette entries present in the Style Kit.
4. Validate: `pnpm validate:spec`. Fix errors in the DSL, not in the schema. Schema changes: additive optional field is L2, breaking change is L3.
5. Run layout and lint; zero errors before render.
6. Add the example to `spec/examples/` with a snapshot of the rendered SVG once the renderer exists.
