# View: setup

Sets a repo's universal standard or adopts a pre-made starter. Its output is `projects/<repo>/profile.md`.

## Modes
- **Set a standard:** the user fills out every field below.
- **Adopt a starter:** the user picks one from `catalog/starters/`; the fields are pre-filled from its profile and only need confirming.

## Fields
| Field | Control | Source |
|---|---|---|
| Repo location | Text input (local path or GitHub URL) | User |
| Repo type | Dropdown | `catalog/repo-types.md` |
| Folder map | Dropdown with tree preview | `catalog/folder-maps/` |
| Off-limits folders | Optional text input | User |
| Naming rules | One tab per area, a style dropdown in each | `catalog/naming/<area>/` |

Naming tabs: backend, frontend, database, API, tests, Git. A tab can be set to "not used".

## Validation
- Repo location is required.
- Every naming tab needs a style or "not used".

## Writes
`projects/<repo>/profile.md` (shape: `templates/profile.md`) and `projects/<repo>/state.md` at stage 01.
