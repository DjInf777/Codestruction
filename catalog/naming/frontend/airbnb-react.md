---
id: airbnb-react
name: Airbnb React
area: frontend
languages: [javascript, typescript]
case:
  components: "PascalCase"
  hooks: "camelCase, use prefix"
  utilities: "camelCase"
patterns:
  - "components/{Thing}.tsx"
  - "hooks/use{Thing}.ts"
example:
  input: "work order card"
  output:
    - "components/WorkOrderCard.tsx"
    - "hooks/useWorkOrders.ts"
---

# Airbnb React

Airbnb's React guide: one component per file, file named after the component.
