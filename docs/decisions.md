# Design decisions

Each entry records a choice about codestruction itself and why it was made.

## D-01 · One profile per repo
Everything project-specific lives in the project's profile. The method, stages and catalog stay universal.

## D-02 · The catalog is the single source of options
The setup form's dropdowns, the tree preview and both agents read the same catalog files. Adding a style means adding one file.

## D-03 · Profiles reference catalog files, they don't copy them
A profile points at `catalog/naming/backend/fastapi-layered.md`, so an improved style file improves every project using it.

## D-04 · Catalog files carry a machine-readable header
The header holds the folder tree, the naming patterns and one worked example, so the dashboard can render and compare structures. The format is in `catalog/README.md`.

## D-05 · The prompt bar writes directives, not raw prompts
A prompt is always wrapped in the current stage's rules and the approved decisions, and saved before sending.

## D-06 · The dashboard runs locally with no server
It is one page opened in the browser that reads this folder directly.

## D-07 · Every stage has the same four files
`stage.md`, `rules.md`, `verification.md`, `report-format.md`. The dashboard and agents treat all stages alike.

## D-08 · No CI release gate
Enforcement happens through agent instructions, the reviewer agent and stage checks, not through a blocking CI gate.
