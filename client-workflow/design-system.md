# Design System

> **Phase 5 of [`../SKILL.md`](../SKILL.md)** - ends at **Gate 4, Design system** ([`approval-process.md`](approval-process.md)).
>
> **Inputs:** the approved `creative-brief.md` from [`creative-direction.md`](creative-direction.md)
> **Use:** [`../templates/design-system-spec.md`](../templates/design-system-spec.md) for the specification, and [`../templates/design-system-page.md`](../templates/design-system-page.md) for the rendered catalog that accompanies it
> **Architecture:** [`../breakdance/global-styles.md`](../breakdance/global-styles.md) for build order, token model and class layers; [`../breakdance/component-standards.md`](../breakdance/component-standards.md) for the component contract. Token values are decided here, for this client — see [`../design-library/README.md`](../design-library/README.md) for why none are inherited
> **Read before writing any CSS:** [`../breakdance/platform-constraints.md`](../breakdance/platform-constraints.md)
> **Accessibility:** [`../research/industry-research/accessibility-wcag-2-2.md`](../research/industry-research/accessibility-wcag-2-2.md)
> **Produces:** `design-system-spec.md`, this client's tokens, selectors and component classes built in their own site, and the design-system page started
> **Next:** [`website-construction.md`](website-construction.md) (phase 6)

## Purpose

Translate the approved creative direction into a small, maintainable system that produces a cohesive site in Breakdance.

## Define

- Color roles: brand, surface, text, border, feedback, and contrast use
- Typography roles: display, headings, body, labels, captions, and buttons
- Spacing, containers, grid, and responsive rules
- Shape, borders, shadow, image, icon, and motion rules
- Buttons, forms, navigation, cards, proof patterns, and conversion components
- Accessibility standards for contrast, focus, content, and interaction

## Build it in Breakdance

Create Global Settings and variables first. Then establish selector collections and class-based components. Use native Breakdance elements wherever possible; reserve custom code for a documented capability gap.

Document every approved component with its purpose, base class, variants, expected content, responsive behavior, and accessibility states. Save only proven shared structures as Global Blocks or library parts.

## The design-system page

Once the approved tokens and foundational classes exist in the site, start the design-system page: a rendered catalog of the tokens, classes, components, and states this site actually uses, built from the site's own Global Settings, variables, selectors, and component classes.

It is a companion to the specification, not a replacement for it. The spec stays the source of truth for approved decisions and the implementation map; the page is the live reference a future builder opens to see what each class looks like here. It is a consumer of the system — never styled with its own private values.

It will be incomplete at Gate 4, which is expected: mark the state rather than leaving sections looking finished. Complete it during construction and verify it at Gate 5. Keep it on staging by default and record the visibility decision in the spec.

Full definition, required sections, sync rules, and review checklist: [`../templates/design-system-page.md`](../templates/design-system-page.md). Do not restate that detail elsewhere.

## Approval output

Gate 4 approves the system specification and a representative preview — not a finished catalog. The client should see a focused summary rather than an overwhelming inventory: type, color, image direction, core components, and a representative page section or two. Once approved, the system becomes the constraint for website construction.
