---
id: microsoft-rest
name: Microsoft REST guidelines
area: api
languages: []
case:
  paths: "lowercase"
  fields: "camelCase"
  versioning: "api-version query parameter"
patterns:
  - "/{things}"
  - "/{things}/{id}"
example:
  input: "work orders"
  output:
    - "GET /workorders?api-version=2026-11-01"
---

# Microsoft REST guidelines

Microsoft's API guidelines: camelCase JSON, explicit versioning, standard error shape.
