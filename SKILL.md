---
name: graphicalism
description: Generate on-brand, editable SVG illustrations by writing a Scene DSL JSON and calling the Graphicalism MCP tools (plan_scene, compute_layout, lint_scene, render_scene, edit_object).
---

# Graphicalism skill (draft, tools not implemented yet)

## When to use

The user asks for illustrations for a landing page, README, deck, article or banner and a brand Style Kit exists or can be chosen.

## Workflow

1. Read the Style Kit (`get_style_kit`). Use only its palette, stroke and character set.
2. Write Scene DSL JSON (see `docs/03-architecture/scene-dsl.md`). Describe semantics only: actors, poses, emotions, props, captions, relations. No coordinates.
3. Call `compute_layout`; read collision warnings and fix the DSL.
4. Call `lint_scene`; repeat until zero errors.
5. Call `render_scene` with format `svg`.
6. For a user correction call `edit_object` with an object id, never regenerate the whole scene.

## Rules

- Captions are real text in system fonts, never drawn paths.
- Keep primitives within the allowed vocabulary: circle, rect, ellipse, polygon, line, path from library assets.
