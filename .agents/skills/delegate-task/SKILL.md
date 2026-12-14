---
name: delegate-task
description: Use when a task involves bulk reading, wide search, mechanical edits, review or a hard design question and you must decide whether and how to hand it to a sub-agent to save parent-context tokens.
---
# Delegate a task

1. Choose the tier: T0 inline, T1 cheap worker, T2 strong advisor (plan/read-only), T3 external agent. Prefer the cheapest tier that can pass the acceptance check.
2. Delegate only if the work would add much more to the parent context than the brief costs. A delegation is a cold start; the sub-agent sees only the brief and the working directory.
3. Write the brief: goal, exact files or paths, constraints, acceptance check, report format (T1: at most 15 lines with paths and evidence), what to skip.
4. Scope permissions: read-only unless the worker edits named paths.
5. Run independent workers in parallel (max 3 [Assumption]); one level deep only.
6. On return: re-run the acceptance check yourself; do not trust unverified claims.
7. If a worker fails the check twice, escalate a tier or do it inline. Do not retry in a loop.
8. Log tier, task and outcome in the final report.
