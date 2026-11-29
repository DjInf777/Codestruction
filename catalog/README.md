# Catalog

Every option the setup form offers. The form's dropdowns, the tree preview and both agents read these files, so adding an option means adding one file.

## File format

Every folder-map and naming file starts with a YAML header the dashboard reads, followed by plain notes for people.

```yaml
---
id: fastapi-layered          # unique within its folder
name: FastAPI layered        # shown in the dropdown
area: backend                # folder-map | backend | frontend | database | api | tests | git
languages: [python]          # empty for language-neutral styles
case:                        # case style per kind of name
  files: snake_case
patterns:                    # paths with {placeholders}
  - "{capability}/router.py"
example:                     # one worked example
  input: work_orders
  output:
    - work_orders/router.py
---
```

`tree` replaces `patterns` in folder-map files: the folders the map creates, with `{capability}` where each capability goes.

## Placeholders
`{capability}` a business capability · `{Capability}` the same in PascalCase · `{thing}` a noun inside a capability · `{segment}` a route segment · `{slug}` a short kebab-case description
