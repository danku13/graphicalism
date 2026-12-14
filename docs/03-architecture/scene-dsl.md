# Scene DSL (draft v0)

```json
{
  "version": "0.1",
  "style_kit": "default-sketch",
  "canvas": { "w": 1200, "h": 800 },
  "layout": { "type": "row", "gap": 40 },
  "objects": [
    { "id": "p1", "type": "person", "pose": "standing", "emotion": "sad", "holds": "laptop" },
    { "id": "s1", "type": "prop", "asset": "server_broken" },
    { "id": "c1", "type": "callout", "text": "Server is down", "target": "s1" }
  ],
  "relations": [ { "from": "p1", "to": "s1", "kind": "looks_at" } ]
}
```

Rules: no coordinates in LLM output; every object has a stable `id`; edits address objects by `id`. Machine schema: `spec/scene.schema.json`.
