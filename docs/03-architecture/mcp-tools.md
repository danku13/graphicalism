# MCP tools (draft)

| Tool | Input | Output |
|---|---|---|
| get_style_kit | kit id | palette, stroke, characters, props |
| plan_scene | text, kit id | Scene DSL JSON (validated) |
| compute_layout | Scene DSL | positions + collision warnings |
| lint_scene | Scene DSL | errors / warnings / auto-fix patch |
| render_scene | Scene DSL, format | SVG / PNG |
| edit_object | scene id, object id, patch | updated Scene DSL + SVG |

Pattern borrowed from excalidrawer: layout call before render call.
