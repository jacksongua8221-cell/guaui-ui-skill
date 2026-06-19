---
name: ui
description: Global UI architecture workflow for Codex. Use when designing, redesigning, reviewing, prototyping, or implementing websites, SaaS pages, dashboards, admin systems, mobile apps, mini programs, healthcare/finance/product UIs, landing pages, or any user-facing interface. Routes the task through reference selection, Product Design/Stitch preview, implementation skill choice, and final UI review.
---

# Guaui UI Architecture

Trigger: `$ui`.

Use this skill to prevent generic AI-looking UI. It makes Codex choose the product surface, reference lane, preview method, implementation chain, and review checklist before building.

## Required Workflow

1. Route the UI task.
2. Choose references.
3. Create a preview before implementation.
4. Prefer `@product-design` / Product Design / Stitch for the preview.
5. Implement only after preview approval, unless the user explicitly waives approval.
6. Run a UI review before claiming completion.

## First Response Template

For new UI or redesign tasks:

```text
UI Route:
- Surface:
- Goal:
- Audience:
- Visual lane:
- References:
- Preview method:
- Skill chain:
- Approval checkpoint:
```

For UI review tasks:

```text
UI Review Route:
- Surface:
- Expected lane:
- Current smell:
- Checks:
- Fix order:
```

## Read The Right Reference

- `references/routing.md`: choose surface, references, and skill chain.
- `references/product-design.md`: Product Design/Stitch preview workflow and DESIGN.md template.
- `references/style-playbooks.md`: detailed UI style rules by category.
- `references/source-sites.md`: how to use Saaspo, Craftwork, 21st.dev, and Mobbin.
- `references/review-checklist.md`: anti-AI-smell, responsive, accessibility, and state checks.
- `references/prompt-recipes.md`: short invocation examples.

## Default Routing

- Enterprise website: Saaspo + Craftwork -> Product Design preview -> impeccable -> frontend-ui-engineering.
- SaaS website: Saaspo + 21st.dev -> Product Design preview -> frontend-ui-engineering -> impeccable polish.
- AI website: Craftwork AI/Tech + Saaspo AI -> frontend-design -> frontend-ui-engineering -> impeccable.
- Mobile app / mini program: Mobbin -> Product Design preview -> baoyu-design -> frontend-ui-engineering.
- Medical app: Mobbin health flows -> calm clinical lane -> frontend-design-review.
- Finance app: Mobbin finance/payment -> restrained trust lane -> frontend-design-review.
- Dashboard/admin: 21st.dev + Mobbin web app flows -> dense work UI -> frontend-ui-engineering.
- Existing ugly UI: impeccable audit -> structure fixes -> frontend-ui-engineering -> review.

## Skill Chain

- `$aks`: assumptions, simplicity, surgical changes, verification.
- `@product-design` / Product Design / Stitch: preview, design system, DESIGN.md.
- `impeccable`: audit, shape, polish, remove AI smell.
- `frontend-ui-engineering`: production UI implementation.
- `baoyu-design`: high-fidelity prototype.
- `frontend-design`: distinctive visual identity.
- `premium-frontend-ui`: premium landing pages.
- `frontend-design-review`: final review.

If a skill is missing, continue manually and tell the user which skill was unavailable.

## Hard Avoids

- default purple/blue AI gradients without reason
- card-in-card layouts
- decorative icon tiles above every section
- app screens that look like compressed websites
- dashboard pages with landing-page spacing
- medical/finance UI that sacrifices trust for spectacle
- building heavy code before preview direction
