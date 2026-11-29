---
id: google-typescript
name: Google TypeScript style
area: frontend
languages: [typescript]
case:
  files: "lowercase with underscores or dashes"
  classes: "PascalCase"
  functions: "camelCase"
  constants: "UPPER_SNAKE"
patterns:
  - "{capability}/{thing}.ts"
example:
  input: "work orders"
  output:
    - "work_orders/scheduler.ts"
    - "class WorkOrderScheduler"
---

# Google TypeScript style

Google's TypeScript guide: lowercase file names, named exports only.
