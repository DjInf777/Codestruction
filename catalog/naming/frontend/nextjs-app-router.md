---
id: nextjs-app-router
name: Next.js App Router
area: frontend
languages: [typescript]
case:
  route folders: "kebab-case"
  components: "PascalCase"
patterns:
  - "app/{segment}/page.tsx"
  - "app/{segment}/layout.tsx"
  - "app/{segment}/loading.tsx"
  - "app/{segment}/error.tsx"
  - "app/api/{segment}/route.ts"
example:
  input: "work-orders"
  output:
    - "app/work-orders/page.tsx"
    - "app/work-orders/[id]/page.tsx"
    - "app/api/work-orders/route.ts"
---

# Next.js App Router

Routes are folders; Next.js's reserved file names define what each route renders.
