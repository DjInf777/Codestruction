---
id: bdd
name: BDD (Given / When / Then)
area: tests
languages: []
case:
  features: "snake_case"
  scenarios: "plain sentences"
patterns:
  - "features/{capability}.feature"
  - "features/steps/{capability}_steps.py"
example:
  input: "work orders"
  output:
    - "features/work_orders.feature"
    - "features/steps/work_orders_steps.py"
---

# BDD (Given / When / Then)

Behaviour written as Gherkin scenarios that business people can read, with step code behind them.
