# Routing

Use this file to choose UI surface, references, and skill chain.

## Fast Router

| Request | Surface | Primary References | Skill Chain |
|---|---|---|---|
| enterprise website | marketing website | Saaspo, Craftwork | `$aks` -> Product Design -> impeccable shape -> frontend-ui-engineering -> impeccable polish |
| SaaS website / pricing / product page | B2B SaaS website | Saaspo, 21st.dev | `$aks` -> Product Design -> frontend-ui-engineering -> impeccable audit/polish |
| AI product website | AI/product website | Craftwork AI/Tech, Saaspo AI | `$aks` -> Product Design -> frontend-design -> frontend-ui-engineering -> impeccable bolder/polish |
| mobile app | native-like app UI | Mobbin | `$aks` -> Product Design -> baoyu-design prototype -> frontend-ui-engineering -> frontend-design-review |
| mini program | short task flow | Mobbin, 21st.dev forms/cards | `$aks` -> Product Design -> baoyu-design -> frontend-ui-engineering |
| medical app | healthcare app | Mobbin health flows | `$aks` -> Product Design -> baoyu-design -> frontend-ui-engineering -> frontend-design-review |
| finance / payment | finance app/site | Mobbin finance/payment, Saaspo Finance | `$aks` -> Product Design -> frontend-ui-engineering -> frontend-design-review -> impeccable quieter |
| dashboard / admin / CRM | work tool | 21st.dev components, Mobbin web app flows | `$aks` -> Product Design if visual system changes -> frontend-ui-engineering -> frontend-design-review |
| premium landing page | premium marketing | Craftwork, Saaspo, 21st.dev hero/CTA | `$aks` -> Product Design -> premium-frontend-ui/frontend-design -> impeccable polish |
| existing ugly UI | redesign/review | same-category references | `$aks` -> impeccable audit/critique -> frontend-ui-engineering -> frontend-design-review |

## Decision Questions

Ask only when the answer changes the design:

1. Is this marketing, product app, dashboard, or review-only?
2. Does success mean conversion, trust, task completion, or information density?
3. Is the target desktop, mobile, mini program, or responsive web?
4. Is there a brand/design system already?
5. Does Product Design/Stitch have a project or selected screen?

If unanswered, use the safest category default.

## Surface Defaults

Marketing:

- first viewport must show product/category
- concrete value proposition
- proof and trust early
- product screenshot, real object, or relevant media
- clear CTA hierarchy

Product app:

- task path is clear
- navigation is predictable
- states are complete
- forms and empty states are polished
- mobile ergonomics are respected

Dashboard/admin:

- high scan density
- visible filters and actions
- tables/lists are first-class
- no marketing-style hero spacing

## Missing Skill Fallback

If a referenced skill is not installed:

1. State the missing skill briefly.
2. Continue using the same role manually.
3. Do not stop unless the missing skill is essential to the deliverable.
