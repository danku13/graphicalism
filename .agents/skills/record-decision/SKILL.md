---
name: record-decision
description: Use when a task contains a decision that is not purely applied implementation: choose the layer (L1/L2/L3), write the note or memo, and act according to the layer.
---
# Record a decision

1. Classify:
   - Reversible by one PR revert or small contained change (target under 1 working day [Assumption]), no public contract change, no money, no data/security impact -> L2 if it is a real choice between options, otherwise L1.
   - Architecture, product, strategy, licensing, breaking public contract, security/privacy, runtime dependency, spend, irreversible action, or any product invariant -> L3.
   - Unsure -> one layer higher.
2. L1: act; the commit message is enough.
3. L2: copy `.agents/notes/_template.md`, fill options, choice, reasons, reversal plan, revisit trigger; link it in the PR; implement; add a line to `INDEX.md`.
4. L3: write the memo with 2-3 options and a recommendation, set `status: needs-owner`, add it to `INDEX.md`, continue only unblocked work, and do not implement the choice.
5. If the owner reclassifies, record it in the note.
