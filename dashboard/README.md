# Dashboard

The local dashboard: one page opened in a browser, with no server and nothing to install. On first open, the user points it at this folder; it reads `catalog/`, `stages/` and `projects/` directly.

The page itself (`index.html`) is built from the view specs in `views/`. Each spec defines one tab: what it shows, what it reads, what it writes.

| View | Purpose |
|---|---|
| `views/setup.md` | Setup form: set a universal standard or adopt a starter |
| `views/prompt-bar.md` | Turns a prompt into a directive for the current stage |
| `views/stages.md` | Stage progress for the selected project |
| `views/decisions.md` | Decisions waiting for the owner's approval |
| `views/reviews.md` | PR reviews and the per-component status table |
| `views/preview.md` | File tree preview and side-by-side structure comparison |
