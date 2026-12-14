# Open-source references

Checked on 2026-12-15 against repository pages.

| Repo | Verified facts | Idea to borrow | Limits |
|---|---|---|---|
| excalidraw/excalidraw-mcp | 5.8k stars, MIT, streams hand-drawn diagrams, interactive fullscreen editing | Streaming canvas, MCP App pattern | Diagrams only |
| guohaonan-shy/excalidrawer | 9 stars, MIT, `compute_layout` + `render_diagram`, deterministic regeneration | Two-step layout then render contract | Six diagram types, no characters |
| riponcm/CharAI | 6 stars, Apache-2.0, skeletal skin (1.3-2.2 KB) + `.char` script, props, two-character contact, SVG/WebM/MP4 export | Script format, props attached to skeleton, `seek(t)` pure-function frames | Side view only, no scenery, only Claude tested, code not human-reviewed; lost to baseline in one run |
| Ahmedn1/scientific-figure-svg | 0 stars, MIT, plan -> deterministic render -> validity fix | Plan-then-render + auto-fix pattern | Scientific figures; box-and-arrow types use a fine-tuned 7B model |

## Not yet verified (candidates)

Chat2SVG, peeps-generator / DiceBear (Open Peeps), elkjs, Yoga, CopilotKit/excalidraw-studio, yctimlin/mcp_excalidraw. [Assumption] they fit; verify license and maturity in Phase 0.
