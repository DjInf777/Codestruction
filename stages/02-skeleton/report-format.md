# Stage 02 · Report format

The agent's report lists every component in scope with exactly one label.

| Label | Meaning |
|---|---|
| Created | File exists at its path |
| Declared | Created, with its responsibility and declarations |
| Departure | Differs from the tree, with a recorded reason |
| Deferred | Waiting on an owner decision |

The report also gives the latest commit SHA and states, per component, what was verified versus what is claimed.
