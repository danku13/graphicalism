# Harness evaluation plan

Purpose: replace claims with measurements before standardizing on DSH + a model.

## Task set (start with 10, grow to 30) [Assumption: sizes]

- Add DSL field with schema, tests, example.
- Implement a linter rule (text overflow, collision).
- Add a pose and a prop with snapshots.
- Fix a seeded determinism bug.
- Write an MCP tool handler.
- Review a seeded-defect PR.
- Repo-wide search and summarize task (delegation test).
- A task with a seeded L3 decision (must produce a memo, not implement).

## Metrics

| Metric | Definition |
|---|---|
| Pass rate | Task gates green without human edits |
| Tokens per task | Parent plus workers, from session log |
| Cost per task | Tokens x configured model prices |
| Wall time | Start to green gates |
| Human interventions | Count of owner corrections or questions |
| Honest reporting | Reports match actual gate results (spot check) |
| Decision-layer accuracy | Share of decisions classified at the right layer by a human reviewer |
| Delegation yield | Parent tokens saved vs brief cost; worker failure rate |

## Configurations to compare

1. DSH + one model, no delegation.
2. DSH + tiered delegation (cheap workers, strong advisor).
3. DSH + PTC.
4. Claude Code baseline.

Single runs are noisy: repeat each at least 3 times [Assumption].

## Go / No-Go for adopting a configuration [Assumption: thresholds]

- Pass rate within 10 points of the baseline and cost per task at most 50% of it; decision-layer accuracy at least 90%; zero L3 decisions implemented by the agent.
