# ADR-0001: LLM writes Scene DSL, not SVG

Status: proposed

## Context
LLMs are unreliable at geometry; plan-then-render projects (scientific-figure-svg, excalidrawer) separate semantics from geometry.

## Decision
LLM output is JSON validated against a schema; geometry is computed by the engine.

## Consequences
+ Determinism, editability, cheap models suffice [Assumption].
- Needs a hand-built library of poses and props (cost [Gap]).
