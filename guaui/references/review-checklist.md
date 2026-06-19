# Review Checklist

Use before claiming UI work is complete.

## Anti-AI-Smell

Check:

- Does it default to purple/blue gradient without reason?
- Are abstract floating cards replacing real product signal?
- Are there icon tiles above every heading?
- Are sections repetitive?
- Is copy vague or generic?
- Does the layout match the product surface?
- Does the app look like a squeezed website?
- Does the dashboard look like a marketing page?

Fix structure before color.

## Product Fit

Check:

- Surface is clear: website, app, mini program, dashboard, landing page.
- Audience and job are reflected in layout.
- Reference lane is visible but not copied.
- Product/category appears in first viewport when marketing.
- Main task is obvious when app/admin.

## Visual Hierarchy

Check:

- One dominant primary action.
- Headings fit their container.
- Body text is readable.
- Dense UIs are compact; marketing UIs have breathing room.
- Important states are not hidden.
- Cards are not nested inside cards.

## Components

Check:

- Buttons have clear affordance.
- Inputs have labels, error states, and focus states.
- Tables have status, empty, loading, and action states.
- Navigation shows current location.
- Modals/drawers have clear close/cancel/confirm actions.
- Mobile touch targets are at least 44px.

## Responsive

Check desktop, tablet, and mobile when relevant:

- no overlapping text
- no clipped buttons
- no horizontal overflow
- first viewport still communicates the product
- nav remains usable
- fixed-format boards/grids keep stable dimensions

## Accessibility

Check:

- contrast is readable
- focus states exist
- controls are keyboard reachable
- icons are not the only source of meaning
- motion can be reduced or is non-essential
- form errors are readable and specific

## Domain-Specific Checks

Healthcare:

- tone reduces anxiety
- critical states are clear
- privacy/security is visible
- red is reserved for true critical states

Finance:

- numbers are clear
- confirmation states are strong
- destructive actions require confirmation
- security/trust signals are present

Dashboard:

- filters are discoverable
- table actions are clear
- bulk actions are safe
- empty/loading/error states are included

Marketing:

- product is visible early
- proof appears before overlong explanation
- CTA is repeated naturally
- hero text is not hidden inside a card

## Verification Evidence

Before final response:

1. Run relevant build/lint/test if code changed.
2. Open or screenshot UI if a browser target exists.
3. Check desktop and mobile viewports for frontend changes.
4. Report what was verified and what was not.
