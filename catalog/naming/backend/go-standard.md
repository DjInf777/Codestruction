---
id: go-standard
name: Go project layout
area: backend
languages: [go]
case:
  files: "lowercase"
  packages: "lowercase, one word"
  exported: "PascalCase"
  unexported: "camelCase"
patterns:
  - "cmd/{app}/main.go"
  - "internal/{capability}/{thing}.go"
  - "internal/{capability}/{thing}_test.go"
example:
  input: "workorders"
  output:
    - "internal/workorders/scheduler.go"
    - "internal/workorders/scheduler_test.go"
---

# Go project layout

The community layout: binaries in cmd/, private packages in internal/. Tests sit beside the code they test, as Go requires.
