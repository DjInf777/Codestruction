# Stage 03 · Report format

The agent's report lists every component in scope with exactly one label.

| Label | Meaning |
|---|---|
| Declared | Contract written |
| Enforced | Declared, and the import and ownership checks pass |
| Departure | Breaks a contract rule, with a recorded reason |
| Deferred | Waiting on an owner decision |

The report also gives the latest commit SHA and states, per component, what was verified versus what is claimed.
