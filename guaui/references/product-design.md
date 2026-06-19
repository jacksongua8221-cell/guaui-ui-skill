# Product Design Preview

Use Product Design/Stitch for preview before implementation whenever available.

## Tool Mapping

Prefer these Product Design/Stitch operations:

- `create_project`: create a project container for a new UI concept.
- `create_design_system`: define palette, typography, shape, density, and design notes.
- `update_design_system`: display or apply the created design system.
- `upload_design_md`: upload DESIGN.md.
- `create_design_system_from_design_md`: generate a design system from DESIGN.md.
- `list_design_systems`: inspect existing systems.
- `apply_design_system`: apply a design system to selected screens.

If tools are exposed as `mcp__stitch`, use them directly. If they are exposed through `@product-design`, use that plugin surface.

## Preview Procedure

New concept:

1. Create project if needed.
2. Create design system.
3. Update/display the design system.
4. Show preview direction and ask for approval.

Existing project:

1. Get project ID and selected screen instance when needed.
2. Create or upload DESIGN.md.
3. Create design system from DESIGN.md.
4. Apply it to selected screens if asset ID and screen instances are available.
5. Ask for visual approval before code.

Missing IDs:

- Ask only for the missing blocking ID.
- If IDs are unavailable, create local HTML/CSS preview instead.

## Preview Must Include

- category and audience
- visual lane
- layout skeleton
- typography direction
- color/token direction
- key components
- interaction states
- reference sources
- implementation chain

## DESIGN.md Template

```markdown
# DESIGN.md - <Project / Surface>

## Product Intent
- Surface:
- Audience:
- Primary job:
- Trust level:
- Conversion/task goal:

## Visual Lane
- Style:
- Avoid:
- Reference sources:
- Personality:

## Layout
- First viewport:
- Navigation:
- Primary sections:
- Secondary sections:
- Empty/loading/error states:

## Tokens
- Primary:
- Accent:
- Background:
- Surface:
- Text:
- Border:
- Success/warning/error:
- Radius:
- Shadow:
- Density:

## Typography
- Heading:
- Body:
- Numeric/data:
- Button/label:

## Components
- Hero:
- CTA:
- Cards:
- Forms:
- Tables/lists:
- Modals/drawers:
- Tabs/filters:
- Toasts/alerts:

## Motion
- Allowed:
- Avoid:
- Duration/easing:

## Accessibility
- Contrast:
- Focus:
- Touch target:
- Keyboard:
- Reduced motion:
```

## Local Preview Fallback

If Product Design is unavailable:

1. Create HTML/CSS prototype.
2. Use real proportions, not pure wireframe blocks.
3. Include representative states:
   - website: hero, feature/pricing, proof/CTA
   - app: home, detail/form, empty/loading/error
   - dashboard: table/list, filters, detail drawer
4. Preview in browser or screenshot when possible.
5. Ask for approval before production implementation.

## Approval Prompt

```text
Preview ready. Please confirm:
1. Does this visual lane match the product?
2. Should it be more premium, quieter, bolder, warmer, more clinical, or more enterprise?
3. Can I proceed to implementation?
```
