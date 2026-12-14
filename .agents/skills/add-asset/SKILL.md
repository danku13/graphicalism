---
name: add-asset
description: Use when adding a pose, character part or prop to the asset library or a Style Kit.
---
# Add an asset

1. Build only from the allowed primitive vocabulary (circle, rect, ellipse, polygon, line) or approved path assets; target 5-10 primitives per prop. [Assumption: limit to be calibrated]
2. Attach points (hands, anchors) are named and documented; props bind to skeleton attach points.
3. Colors come from Style Kit tokens, never literals.
4. Add a snapshot test with a fixed seed and a Style Kit registry entry.
5. Check readability at 64 px and 512 px.
6. Record asset license and author in the registry. Assets within the existing Style Kit are L1; a new Style Kit or character system is L3 (product).
