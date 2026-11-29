---
id: feature-sliced
name: Feature-Sliced Design
area: frontend
languages: [javascript, typescript]
case:
  slices: "kebab-case"
  segments: "fixed names"
patterns:
  - "app/"
  - "pages/{slice}/"
  - "widgets/{slice}/"
  - "features/{slice}/"
  - "entities/{slice}/"
  - "shared/"
example:
  input: "work-order"
  output:
    - "entities/work-order/ui/"
    - "entities/work-order/model/"
    - "features/schedule-work-order/"
---

# Feature-Sliced Design

Layers from app down to shared; each slice split into ui, model, api and lib segments. Imports only point downward.
