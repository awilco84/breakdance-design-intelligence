# Platform Constraints

> **Constraints that apply at every phase of [`../SKILL.md`](../SKILL.md).** Read before writing CSS or importing settings - phases 5 and 6.
>
> **Architecture built on these rules:** [`global-styles.md`](global-styles.md), [`component-standards.md`](component-standards.md), [`responsive-standards.md`](responsive-standards.md)
> **Checked at Gate 5:** section 6 of [`../templates/design-review.md`](../templates/design-review.md)

## Purpose

Record the Breakdance behaviors that silently break a design system, so a build does not have to rediscover them. Every rule here was verified against a live Breakdance install through the builder's own instructions and selector output, not inferred from general CSS knowledge.

Read this before writing CSS or importing settings. The architecture in `global-styles.md` is shaped by these constraints; the reasons live here.

## Before anything is changed

| Action | Required first step | Why |
| --- | --- | --- |
| Importing Global Settings | Export a backup | An import can replace existing shared configuration |
| Changing an existing class | Read it back complete with `get-css-selectors` (`include_properties: true`, filtered by `names`) | An import replaces a rule; it does not patch it |
| Styling any page | Enable Modern Normalize | Browser default margins otherwise double up with gap |
| Naming a class with a prefix | Read `css_prefix` from `site-info` | A site has one prefix; two conventions is a maintenance fault |
| Rebuilding a section | Delete the old one in the same pass | `html-to-page` only appends |

## Importing CSS replaces, it does not patch

A rule sent to the builder replaces that selector's properties at the breakpoint it targets. Sending a one-declaration color fix to a button class leaves the class with a color and nothing else: its display, padding, border, radius, and transition are gone and the component renders unstyled. The same is true inside a media query, which replaces that breakpoint's whole property set.

**Rule.** To change anything about an existing class or nested selector, read it back with `include_properties: true`, then re-import the selector's complete rule — every declaration it had, media queries included — with the change folded in. Batch all affected selectors into one `insert-stylesheet` call.

The response's `warnings` name each selector, breakpoint, and property that was dropped. A warning is a receipt: expected when retiring declarations deliberately, a defect when it lists properties the change never meant to touch. In that case the rule is already gone — read it back and re-import it complete before building anything on top of it.

## Builder default styles outrank inheritance

Breakdance emits bare-tag rules driven by Global Settings, before any imported CSS:

- `body` — background-color, color, font-family, font-size
- `h1`-`h6` — color, font-size, font-family
- `a` and `a:hover` — color

Earlier source order only loses ties, so two consequences follow and both are load-bearing:

**A direct tag rule beats an inherited value.** Setting `color` on a section or container does not recolor the headings or links inside it, because a bare `h1` rule matches the heading element directly and a direct match beats inheritance at any specificity. Every heading on a dark or colored surface needs `color` on its own class, or it renders in the default near-black.

**A link hover state outranks a single class.** `a:hover` has specificity (0,1,1); a one-class rule such as a button class has (0,1,0). A hover or focus rule that changes background but omits `color` lets the default link hover color win.

**Rule.** Set `color` explicitly on the element's own class for every heading and every interactive element, at rest and in each state. That is sufficient. Never add a reset or an importance flag to beat these defaults.

This is why an inverse section modifier must carry explicit heading-color overrides rather than relying on a color set on the section, and why every button state restates its color.

## Modern Normalize is the only sanctioned reset

Breakdance resets nothing by default. The normalize it loads zeroes `body` margin but deliberately keeps browser default margins and padding on headings, paragraphs, lists, blockquotes, figures, definition lists, and preformatted text. CSS written as though a utility-framework reset were present renders with spacing the design never set, doubling up with flex and grid gap.

Enable Modern Normalize with `set-settings` (`advanced.modern_normalize_enabled: true`) before styling. It zeroes margin and padding at zero specificity, so any spacing a class deliberately sets still wins, including inside media queries. `site-info` reports the current state.

- Never hand-import a tag-level reset.
- List markers are not reset, so any list used as navigation or layout needs `list-style: none` on its own class.
- On a site with existing hand-built pages, ask before enabling it: content relying on browser defaults will visibly tighten.

## Grid tracks need an explicit minimum

Never a bare single-fraction track. Its implicit `auto` minimum lets a long word or large image blow the track out and force horizontal overflow.

- Fixed column count sharing space equally: `minmax(0, 1fr)`.
- Responsive card grid: `repeat(auto-fit, minmax(PX, 1fr))`. The pixel floor both sets the wrap point and avoids the auto-minimum problem.

Pairing the floor with a `min(100%, PX)` expression keeps a single card from overflowing a narrow viewport.

## Breakpoints

Desktop-first and max-width. Build at base, then override downward only where the layout or content needs it; base values cascade down.

| Breakpoint | Media query |
| --- | --- |
| Desktop | base, no query |
| Tablet Landscape | max-width 1119px |
| Tablet Portrait | max-width 1023px |
| Phone Landscape | max-width 767px |
| Phone Portrait | max-width 479px |

Copy queries verbatim from `get-breakpoints` rather than typing remembered values. Many elements expose per-breakpoint design properties, which are preferable to custom CSS; check `get-element-schemas`.

A fluid clamp on type and section spacing removes most need for breakpoint overrides at all. Prefer it to a stack of per-breakpoint font sizes on repeated elements.

## Fonts load themselves

Naming a Google font, or a registered custom font, anywhere in imported CSS loads the webfont automatically. Never add an at-font-face block, an at-import, or a link tag, and never fall back to a system stack on the assumption that webfonts are unavailable.

- The real family name must come first in the value. Quotes and trailing fallbacks are fine; they are replaced with the font's own fallback.
- Prefer a root-level variable for a site-wide font role, then reference it.
- Families matching no known webfont pass through and load nothing.

## Selectors are emitted unscoped

A registered selector renders exactly as named, matching Breakdance's own default selectors so it shares their specificity and cascade position. Keep specificity low, nest only into a component's own parts, and reserve importance flags for unavoidable third-party markup.

## One prefix per site

A site has a single class prefix, returned as `css_prefix` by `site-info` and `get-css-selectors`, trailing dash included. Use it. Record a different prefix through `insert-stylesheet`'s `css_prefix` argument only when establishing the site's design system for the first time, or when asked for a specific one. Two agents each inventing a prefix leaves the site with parallel conventions.

## HTML markers

`html-to-page` consumes `bd-` prefixed attributes and emits real elements or bindings; they never survive as custom attributes.

| Attribute | On | Becomes |
| --- | --- | --- |
| `bd-loop` (products, posts, terms) | collection container | A loop element repeating a Global Block built from the container's inner HTML |
| `bd-loop-name` | a loop container | Names that Global Block in the builder's block list |
| `bd-limit`, `bd-orderby`, `bd-order`, `bd-category`, `bd-featured`, `bd-taxonomy`, `bd-hide-empty`, `bd-query` | a loop container | The loop's query; ignored on archive templates |
| `bd-bind` | any tag that renders text | The element renders a dynamic field instead of its own text |
| `bd-href` | an anchor | The link URL bound to a field |
| `bd-src`, `bd-alt` | an image | Image and alt text bound to fields |
| `bd-params` | any bound element | Shortcode params: truncate, fallback, beforecontent, aftercontent |
| `bd-animate` plus duration, delay, distance, offset, ease, once, disable-at | any element | A scroll-triggered entrance animation |
| `bd-woo` | an empty placeholder | A WooCommerce part; call `get-ecommerce-instructions` first |

The `bd-` prefix is reserved, so a misspelled marker is dropped with a warning rather than left as dead markup. A valid marker on an element with no slot for it reports the same way: an image source marker on a div, a text binding on a table row or horizontal rule, a query marker with no loop. Read the `warnings` every call returns.

Everything else is preserved verbatim as custom attributes — `id`, `role`, ARIA attributes, data attributes, `target` — so accessibility attributes, analytics hooks, and test ids survive conversion. Tags survive too, including tables, definition lists, `address`, `hr`, and `details`; only document-level tags fall back to a div.

## Bound images do not disappear when empty

A bound image whose field resolves to nothing renders a 540x540 placeholder SVG rather than an empty source, so an empty-source attribute selector never matches and an optional image shows a grey tile.

**Rule.** Give every optional bound image a display condition: `set-element-conditions` with `ruleSlug: "dynamic-data"`, `operand: "is not empty"`, and the field's shortcode in `ruleDynamic`.

## Scoped variable overrides

To flip a global variable for one element and its descendants — a dark section that should invert text and surface without changing those variables site-wide — use `set-element-variable-overrides`, not an imported root rule. It writes the override scoped to that element's own selector, cascading to descendants without leaking outside the subtree. Each entry needs only the variable's id and the overriding value.

A variable's value may also be keyed by breakpoint id, and root declarations inside a breakpoint media query do the same for variables created by that import.

## Building is not editing

`html-to-page` only adds: it appends a converted tree under a parent. It is right for a new page or section and wrong for changing something already on the post. Rewording a headline, swapping a photo, or relabeling a button is `edit-post` on the existing element, found with `get-post-tree`; re-running `html-to-page` leaves the old copy in place and adds a second below it.

`edit-post` rejects properties that do not match the schema, so call `get-element-schemas` first. Reserve it for editing existing content and for what HTML cannot express: forms, dynamic widgets, and native design properties.

## Verify before calling it done

- `preview-post` renders the frontend HTML of a whole post; `include_css` also returns the CSS generated from the tree, `include_header_footer` the applicable header and footer.
- `preview-element` renders a single element by id.
- `preview-global-settings-css` renders the base stylesheet every page loads. Call it before writing page CSS, because its rules set color and font-family directly on the body, headings, and links.
- `get-post-tree` confirms the structure the conversion produced.

An empty `warnings` array plus a rendered tree is the minimum evidence that a pattern converts. Static review of CSS cannot catch a rejected marker.
