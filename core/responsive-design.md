# Responsive Design

> **Standard - content priority as available space changes.** Applies at every phase of [`../SKILL.md`](../SKILL.md).
>
> **Implemented through:** [`../breakdance/global-styles.md`](../breakdance/global-styles.md), [`../breakdance/component-standards.md`](../breakdance/component-standards.md), [`../breakdance/responsive-standards.md`](../breakdance/responsive-standards.md)
> **Checked at Gate 5:** [`../templates/design-review.md`](../templates/design-review.md)

## Principle

Responsive design is not shrinking a desktop composition. It is preserving the content’s priority, clarity, and usability as the available space changes.

Start with the smallest useful layout, then add complexity only when the space can support it.

## Content priorities

For every section, identify:

1. The information that must appear first on a phone.
2. The content that can stack, shorten, collapse, or move later.
3. The interaction that must remain easy to reach and use.

Mobile layouts should not merely be desktop layouts in one column. They may need different image crops, shorter labels, reordered content, fewer decorative elements, or a different navigation pattern.

## Layout rules

- Use flexible containers, fluid widths, and meaningful minimum/maximum sizes.
- Let grids collapse based on available room, not just device labels.
- Preserve a comfortable reading measure and touch-friendly spacing.
- Avoid fixed heights for text-bearing areas.
- Test real content lengths; placeholder copy hides wrapping problems.
- Keep critical actions visible without trapping people in persistent overlays.

## Images and media

Choose aspect ratios and focal points that survive narrow crops. Decorative media can be simplified or hidden on small screens; informative media must remain understandable. Provide useful alternative text for meaningful images.

## Interaction

Design for touch first: controls need enough size and separation, hover-only information needs an alternate path, and menus must be easy to open, navigate, and dismiss. Keyboard focus and visible focus states remain required at every size.

## Testing sequence

Review each page at narrow mobile, wide mobile, tablet, standard desktop, and wide desktop widths. At each size, check:

- Message order and heading wraps
- Navigation and primary CTA access
- Horizontal overflow
- Cards, grids, and forms
- Image focal points and loading behavior
- Text size, contrast, and tap targets

## Decision rule

When responsive behavior creates a tradeoff, protect comprehension and conversion before preserving an exact desktop composition.
