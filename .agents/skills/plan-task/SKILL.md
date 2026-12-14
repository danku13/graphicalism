---
name: plan-task
description: Use before any change touching more than two files, the DSL schema, MCP tool signatures or the renderer. Produces a short plan, risks, decision classification and a todo list before editing.
---
# Plan a task

1. Restate the goal and acceptance criteria in at most 3 lines.
2. List affected files, schema/API surfaces and consumers.
3. List open decisions and classify each as L1, L2 or L3 (see AGENTS.md). Use `record-decision` for L2 and L3.
4. Name the 1-3 biggest risks (determinism, schema compatibility, library cost) and how a test will catch each.
5. Decide what to delegate (see `delegate-task`) and what stays inline.
6. Split into steps of one commit each; create the todo list.
7. Ask the owner only for L3 questions that block the work; otherwise proceed.
8. After finishing, compare the result with the criteria and report Changes / Checks / Limits.
