---
id: atomic
name: Atomic design
area: frontend
languages: [javascript, typescript]
case:
  components: "PascalCase"
patterns:
  - "components/atoms/{Thing}.tsx"
  - "components/molecules/{Thing}.tsx"
  - "components/organisms/{Thing}.tsx"
  - "components/templates/{Thing}.tsx"
example:
  input: "work order card"
  output:
    - "components/molecules/WorkOrderCard.tsx"
---

# Atomic design

Components grouped by size, from single elements up to page templates. Organizes UI only, not business logic.
