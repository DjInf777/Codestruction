# Stage 05 · Report format

The agent's report lists every component in scope with exactly one label.

| Label | Meaning |
|---|---|
| Registered | Known to its registry |
| Composed | Registered, and its dependencies are built |
| Connected | Composed, and bound to its execution path |
| Executable | Connected, and runs end to end |
| Restricted by governance | Deliberately limited by an approved rule |
| Deferred | Waiting on a genuine unresolved authority decision |

The report also gives the latest commit SHA and states, per component, what was verified versus what is claimed.
