# View: decisions

The queue of decisions waiting for the owner. Each card shows the question, the recommendation, the conditions, and approve / approve with conditions / reject.

Reads and writes: `projects/<repo>/decisions/S<stage>-D<nn>.md` (shape: `templates/decision.md`). Approving changes `status` and records the date.
