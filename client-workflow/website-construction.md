# Website Construction

> **Phases 6 and 8 of [`../SKILL.md`](../SKILL.md)** - the build, then launch at **Gate 6** ([`approval-process.md`](approval-process.md)). The review between them is [`../templates/design-review.md`](../templates/design-review.md) at **Gate 5**.
>
> **Inputs:** the approved `design-system-spec.md` from [`design-system.md`](design-system.md), and the design-system page started there ([`../templates/design-system-page.md`](../templates/design-system-page.md))
> **Constraints:** [`../breakdance/platform-constraints.md`](../breakdance/platform-constraints.md) - building is not editing, and an import replaces a rule rather than patching it
> **Responsive:** [`../breakdance/responsive-standards.md`](../breakdance/responsive-standards.md)
> **Components:** [`../breakdance/component-standards.md`](../breakdance/component-standards.md)
> **Produces:** the staging site and the completed design-system page, then the launch record in section 11 of [`../templates/design-review.md`](../templates/design-review.md)

## Purpose

Build the approved strategy and design system into pages that are clear, responsive, accessible, and simple to maintain.

## Build sequence

1. Establish Breakdance Global Settings, variables, selectors, and core components.
2. Build shared header, footer, navigation, and conversion patterns.
3. Map each page around its primary visitor question and action.
4. Assemble pages from native elements and approved component classes.
5. Add real content, proof, media, and responsive behavior.
6. Keep the design-system page current as classes and components are added.
7. Test before styling exceptions become permanent.

## Construction rules

- Use the design system; do not rebuild a shared pattern with local styling.
- Keep source content semantic and page structure understandable in Breakdance’s navigator.
- Use Global Blocks only where synchronized updates are intended.
- Test real content rather than placeholder text before considering a section complete.
- Preserve a single primary action per page and place proof near the claims it supports.
- When a class, component, token, or meaningful state is added or changed, update the design-system page and its class index in the same pass. A stale catalog entry is worse than a missing one, because it will be reused.

## Build checks before Gate 5

These are the builder's own checks, run before handing the site over for review. Check every target breakpoint, keyboard focus, image alternative text, heading hierarchy, navigation, forms, links, load behavior, and primary conversion path. Reconcile the design-system page's class index against the classes actually registered on the site. Record unresolved issues explicitly rather than hiding them in last-minute exceptions.

Clearing these is not the review. The detailed Gate 5 review is [`../templates/design-review.md`](../templates/design-review.md), which covers page-by-page findings, system compliance, components, the responsive sweep, accessibility, build integrity, and the design-system page. Gate 5 records and fixes what it finds; Gate 6 then rechecks launch readiness against the corrected build — see [`approval-process.md`](approval-process.md).
