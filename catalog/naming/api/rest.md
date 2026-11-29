---
id: rest
name: REST resources
area: api
languages: []
case:
  paths: "kebab-case plural nouns"
  fields: "snake_case or camelCase, set in profile"
patterns:
  - "/{things}"
  - "/{things}/{id}"
  - "/{things}/{id}/{children}"
example:
  input: "work orders"
  output:
    - "GET /work-orders"
    - "GET /work-orders/{id}"
    - "POST /work-orders/{id}/visits"
---

# REST resources

Nouns in paths, verbs as HTTP methods.
