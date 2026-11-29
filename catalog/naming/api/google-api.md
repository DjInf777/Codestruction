---
id: google-api
name: Google API design guide
area: api
languages: []
case:
  collections: "camelCase plural"
  fields: "camelCase"
  custom methods: ":verb suffix"
patterns:
  - "/v1/{parents}/{parent}/{things}/{thing}"
  - "/v1/{things}/{thing}:{verb}"
example:
  input: "work orders"
  output:
    - "/v1/clients/123/workOrders/456"
    - "/v1/workOrders/456:schedule"
---

# Google API design guide

Google's resource-oriented design (AIPs): hierarchical resource names, standard methods, custom methods after a colon.
