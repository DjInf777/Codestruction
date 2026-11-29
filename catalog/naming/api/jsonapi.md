---
id: jsonapi
name: JSON:API
area: api
languages: []
case:
  paths: "plural nouns"
  documents: "type, id, attributes, relationships"
patterns:
  - "/{things}"
  - "/{things}/{id}?include={relation}"
example:
  input: "work orders"
  output:
    - "GET /work-orders/456?include=client"
---

# JSON:API

A full specification for request and response documents, including relationships, includes and sparse fields.
