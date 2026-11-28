# Responsive Standards

> **Architecture for phases 5 and 6 of [`../SKILL.md`](../SKILL.md)**.
>
> **Principle behind it:** [`../core/responsive-design.md`](../core/responsive-design.md) - **Breakpoint list, and why fluid values beat overrides:** [`platform-constraints.md`](platform-constraints.md)
> **Classes it applies to:** [`global-styles.md`](global-styles.md), [`component-standards.md`](component-standards.md)
> **Swept at Gate 5:** section 4 of [`../templates/design-review.md`](../templates/design-review.md)

## Source of truth

Set base values at the desktop level, then make focused overrides at smaller Breakdance breakpoints only where the layout or content needs a different treatment. Responsive styling should be owned by the same token, selector, or component that owns the desktop rule.

Avoid creating a second mobile-only component when a responsive variation of the shared component will work. Use a distinct mobile pattern only when the information or interaction truly changes.

## Class-first responsive rules

Responsive changes to a reusable pattern belong on its selector, not on each element instance. For example, `c-card` should define how its spacing, grid behavior, and title scale adjust; individual cards should not need the same collection of overrides.

Local breakpoint changes are allowed for content-specific conditions, including an image focal point, a unique content order, or an isolated space constraint. If the change appears twice, reconsider whether it should become part of the component standard.

## Layout rules

- Start each section with a narrow-screen reading order that makes sense without side-by-side columns.
- Use grids that reduce columns as space becomes constrained; do not depend on device names alone.
- Keep text inside readable maximum widths and avoid fixed heights around variable copy.
- Preserve target sizes, form spacing, and scroll comfort on touch screens.
- Let nonessential decoration simplify or disappear before hiding meaningful content.
- Confirm that sticky, absolute, and overflow behavior remains useful at smaller widths.

## Typography rules

- Use the approved type roles and fluid scale; do not make ad hoc mobile font sizes on repeated elements.
- Allow headlines to wrap naturally and shorten copy when a forced line break would harm smaller layouts.
- Maintain readable body size, line height, contrast, and spacing at every breakpoint.

## Images and media

Set intentional aspect ratios and object positions through shared component rules where possible. Test the actual focal point at every breakpoint. If an image contains meaning, do not replace it with a purely decorative mobile treatment without retaining the information elsewhere.

## Navigation and interaction

Use Breakdance navigation and menu elements rather than a custom-coded substitute whenever possible. Test that menus, accordions, tabs, forms, and popups remain keyboard-accessible and usable with a thumb. Do not put essential instructions or actions behind hover-only interactions.

## Pre-launch checks

Check narrow mobile, wide mobile, tablet, standard desktop, and wide desktop views for every page and reusable component:

- No horizontal scrolling or clipped content
- Clear message order and readable heading wraps
- Working navigation, forms, and primary calls to action
- Appropriate grid collapse, spacing, and image crops
- Visible focus states and usable touch targets
- No component relying on an unexplained local override
