---
id: jest-colocated
name: Jest, co-located
area: tests
languages: [javascript, typescript]
case:
  files: "{Thing}.test.tsx"
patterns:
  - "{path}/{Thing}.test.tsx"
example:
  input: "work order card"
  output:
    - "components/WorkOrderCard.test.tsx"
---

# Jest, co-located

Each test file sits next to the file it tests. Conflicts with the structure principle that tests sit apart, so record it as a departure if chosen.
