# Global Styles

> **Architecture for phase 5 of [`../SKILL.md`](../SKILL.md)** - Gate 4, Design system.
>
> **Why these rules exist:** [`platform-constraints.md`](platform-constraints.md)
> **Components:** [`component-standards.md`](component-standards.md) - **Responsive:** [`responsive-standards.md`](responsive-standards.md)
> **Why token values are never carried in from another project:** [`../design-library/README.md`](../design-library/README.md)
> **Recorded in:** [`../templates/design-system-spec.md`](../templates/design-system-spec.md) - **Rendered and indexed in:** [`../templates/design-system-page.md`](../templates/design-system-page.md) - **Audited at Gate 5:** section 2 of [`../templates/design-review.md`](../templates/design-review.md)

## Rule of ownership

Define a style at the highest level that truthfully owns it. A brand-wide decision belongs in Global Settings; a repeated visual pattern belongs in a selector or preset; a single meaningful exception may live on the element. Do not solve a shared problem with repeated local styling.

## Build order

Set up each client site in this order before building page sections:

1. Global colors and gradients
2. Typography families, weights, text styles, and presets
3. Container widths, default horizontal padding, and global spacing
4. Button and form defaults
5. Variables for recurring values
6. Selector collections and component classes
7. Reusable Global Blocks and Design Library parts

Breakdance Global Settings should be the source of truth for site-wide colors, typography, buttons, forms, and containers. Export a backup before importing settings because imports can replace existing shared configuration.

## Token model

Create tokens by purpose, not by appearance. A value should explain its role without requiring a designer to remember its hex code or pixel value.

| Layer | Examples | Use |
| --- | --- | --- |
| Brand color | `brand-primary`, `brand-accent` | Brand recognition and primary emphasis |
| Surface color | `surface-base`, `surface-muted`, `surface-inverse` | Page and component backgrounds |
| Text color | `text-primary`, `text-muted`, `text-on-dark` | Readable content and contrast |
| Border color | `border-subtle`, `border-strong` | Boundaries and input states |
| Spacing | `space-xs` through `space-2xl` | Padding, margins, gaps, section rhythm |
| Shape | `radius-sm`, `radius-md`, `radius-lg` | Intentional corner treatment |
| Motion | `transition-fast`, `transition-base` | Consistent, restrained feedback |

Use Global Colors for palette entries and Variables for values that recur in component rules. Do not introduce raw values into a component when an approved token already exists.

## Class architecture

Use selector collections to organize shared classes. Keep names readable, lowercase, and based on the role rather than the page where they first appeared.

| Collection | Prefix | Examples |
| --- | --- | --- |
| Type roles | `t-` | `t-display`, `t-h2`, `t-body`, `t-label`, `t-measure` |
| Layout | `l-` | `l-section`, `l-container`, `l-stack` |
| Components | `c-` | `c-card`, `c-button`, `c-faq` |
| Utilities | `u-` | `u-text-center`, `u-sr-only` |
| States | `is-` / `has-` | `is-active`, `has-media` |

The type layer is separate from components on purpose. A text style is chosen by the role the content plays, independently of the HTML tag the document outline requires, so a card title and a section heading can share one role without sharing a component. Keeping type out of the component layer is what stops each new section inventing its own sizes.

Every class also carries the site's prefix. A site has exactly one, returned as `css_prefix` by `site-info` and `get-css-selectors`; read it rather than inventing one, and record a new prefix only when establishing the design system for the first time. See `platform-constraints.md`, "One prefix per site".

Use one component class plus a small number of purposeful modifiers, such as `c-card c-card--featured`. Avoid page-specific class names and long chains of utility classes used as a substitute for a component.

## Selector practices

- Style the base class first, then use nested selectors only for its own internal parts.
- Keep selector specificity low and do not use `!important` except when overriding unavoidable third-party markup.
- Create hover, focus, and active states in the selector’s state controls, not as a duplicate component.
- Use local element styling only for content-driven exceptions such as a uniquely cropped image or a one-off layout adjustment.
- Name classes without a leading period when applying them to an element; Breakdance handles the selector reference.

## Local styling audit

Before a page is approved, inspect for repeated local colors, typography, spacing, borders, shadows, or interactions. Promote any repeated decision into a token, preset, or class before it becomes a maintenance problem.
