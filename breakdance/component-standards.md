# Component Standards

> **Architecture for phases 5 and 6 of [`../SKILL.md`](../SKILL.md)**.
>
> **Tokens and class layers:** [`global-styles.md`](global-styles.md) - **Platform behavior:** [`platform-constraints.md`](platform-constraints.md) - **Responsive:** [`responsive-standards.md`](responsive-standards.md)
> **Why nothing is pre-built or pre-valued:** [`../design-library/README.md`](../design-library/README.md)
> **Recorded in:** section 5 of [`../templates/design-system-spec.md`](../templates/design-system-spec.md) - **Rendered with live examples in:** [`../templates/design-system-page.md`](../templates/design-system-page.md) - **Reviewed at Gate 5:** sections 3 and 7 of [`../templates/design-review.md`](../templates/design-review.md)

## Default implementation hierarchy

Choose the least custom solution that preserves the intended experience:

1. **Native Breakdance element** — use a purpose-built element when it has the needed semantics and behavior.
2. **Native element with shared selector classes** — the standard choice for repeated layouts and visual patterns.
3. **Global Block** — use when the same finished structure and content pattern must stay synchronized across placements.
4. **Design Library part** — use for an approved starting point that may be customized independently after insertion.
5. **Custom CSS or code** — use only for a documented platform limitation, advanced interaction, or third-party integration.

Do not recreate a native element’s behavior with generic containers and code just to gain styling freedom. Use specialized elements for menus, forms, loops, media, tabs, accordions, and other behaviors Breakdance already owns.

Levels 2 and 3 are built on the token roles and class layers in `global-styles.md`. Those roles are the same on every project; their values are not. Build them in the client's own site from that client's approved creative brief — there is no shared starter set to import, and `../design-library/README.md` explains why.

## Core element choices

| Need | Preferred Breakdance solution |
| --- | --- |
| Page structure | Section, Container, Div, Grid, or Columns |
| Text content | Heading, Text, Rich Text, or Text Link |
| Images and video | Image, Video, or the appropriate media element |
| Calls to action | Button or Text Link, using shared button presets/classes |
| Navigation | Header Builder and Menu Builder elements |
| Forms | Breakdance form elements and global form settings |
| Repeated dynamic content | Post List, loop builders, repeaters, or other dynamic elements |
| Shared site-wide content | Global Block |
| Semantic, selector-led layout | Fundamental elements where appropriate |

Fundamental elements are useful when a layout needs semantic markup and selector-based styling. They are not a reason to replace specialized Breakdance elements that provide behavior, accessibility, or dynamic-data support.

## Component anatomy

Each reusable component should have a clear contract:

- **Purpose:** the problem it solves and when it should be used.
- **Base class:** the shared visual and layout rule, for example `c-card`.
- **Parts:** child roles only when necessary, such as `card-title` and `card-meta` within the card selector.
- **Variants:** intentional modifiers, for example `c-card--featured`.
- **States:** hover, focus, expanded, selected, and disabled behavior.
- **Content limits:** expected title length, image ratio, and amount of supporting copy.
- **Responsive behavior:** what stacks, hides, changes order, or scales.

Do not make a component global until it has a stable purpose and has been used or reviewed in more than one realistic context.

## Global Blocks versus library parts

Use a **Global Block** when changing it later must update every placement: headers, footers, a campaign banner, a legal notice, a consistent CTA, or a repeated trust strip. Editing a Global Block changes all of its references.

Use a **Design Library part** when it is a proven section pattern that should provide a fast starting structure but become independently editable: a hero, service grid, testimonial group, or contact section.

## Required component states

Every interactive component must have visible keyboard focus and clear hover or active feedback where applicable. Buttons, links, menus, forms, tabs, accordions, and modal triggers must work without relying on hover alone.

## Component review

Before adding a component to the library, verify that it:

- Uses approved tokens and shared classes
- Uses the appropriate native Breakdance elements
- Has clean content structure and sensible HTML semantics
- Works with realistic content and at all target breakpoints
- Has no unexplained local styling or custom code
- Has an understandable name, purpose, and variant system
