---
name: review-change
description: Use to review a diff or PR in this repo before merge. Read-only; reports findings by severity.
---
# Review a change

Check in order:
1. Determinism: unseeded randomness, time, locale, floating-point ordering.
2. Schema and MCP compatibility: all consumers updated, upgrade guide entry for breaking changes.
3. Linter not bypassed; no LLM-generated SVG at runtime.
4. Tests prove the changed path rejects an invalid case, not only accepts a valid one.
5. Decision layers: L2 choices have notes; L3 choices were not made by the agent.
6. Docs updated, claims tagged, no invented numbers.

Output: findings as Blocker / Major / Minor with file and line, then a one-line verdict. Do not edit files.
