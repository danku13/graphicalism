# Decision rights: three layers

Principle: the agent owns execution and cheap reversible choices; the repository owner owns direction and anything costly to undo.

| Layer | Who decides | Test | Examples | Record |
|---|---|---|---|---|
| L1 Applied | Agent | Inside agreed design; trivially undone | Naming, local refactor, test layout, bug fix, formatting, asset inside a Style Kit | Commit message |
| L2 Reversible, adequate cost | Agent, after justification | Undone by one PR revert or small contained change [Assumption: under 1 working day]; no public contract, money, data or security impact | Algorithm in a module, internal module boundary, additive optional DSL field, dev-only dependency | Decision note before implementing, linked in PR |
| L3 Owner | Repository owner | Architecture, product, strategy, licensing, breaking public contract, security/privacy, runtime dependency, spend, irreversible action, product invariants | New Style Kit system, pricing, DSL breaking change, switching renderer, publishing a package, repo visibility | Decision memo `needs-owner`, owner decision recorded |

## Agent behavior at L3

1. Stop before implementing the choice. 2. Write a memo with 2-3 options, recommendation, risks, cost of reversal, tagged claims. 3. Continue unblocked work. 4. Report pending L3 memos in every task report.

## Edge cases

- Unsure between layers: take the higher one.
- Many L2 decisions drifting in one direction (for example repeated new dependencies) become an L3 question; the agent raises it.
- Owner may reclassify any decision and may pre-approve a class of L2/L3 decisions; record that in notes.
- Security-relevant fixes: agent fixes the bug (L1/L2) but reports and asks the owner for anything that changes policy or exposure (L3).

## Why this split

Fewer interrupts for the owner on cheap choices; a written trail for reversible ones; no silent strategic drift. [Assumption: benefit measured by interventions per task in harness-eval]
