# Modern CSS: what is safe to rely on

> **Standing constraint.** Applied when writing any CSS — phases 5 and 6 of [`../../SKILL.md`](../../SKILL.md).
>
> **Platform rules that override anything here:** [`../../breakdance/platform-constraints.md`](../../breakdance/platform-constraints.md)

**Sources:** MDN Baseline status per feature — <https://developer.mozilla.org/en-US/docs/Web/CSS/>. Verified 2026-11-28.
**Confidence:** high for the four features whose Baseline statements were read directly from MDN and are quoted below. Lower for the rest, which are marked as needing a check before use.
**Limitation:** Baseline describes browser support only. It says nothing about whether Breakdance's selector registration and CSS import accept a given syntax — that is a separate question, answered in the right-hand column and ultimately by importing and calling `preview-post`.

## Why this note exists

Two failures cost time on a build. Avoiding a feature that has been safe for years means writing breakpoint overrides and wrapper divs that a one-line modern property would have handled. Relying on one that is not yet safe means a layout that silently differs for part of the audience.

Baseline settles the first question. The second — whether the builder accepts it — has to be verified in the builder, which is why nothing here is treated as proven until it survives an import.

## Verified status

| Feature | MDN Baseline | Use in Breakdance |
| --- | --- | --- |
| `@container` size queries | **Widely available**, "available across browsers since February 2023" | Safe. Worth preferring over breakpoints for a component whose layout should respond to its container rather than the viewport — a card in a sidebar versus the same card in a wide grid. The builder's own breakpoints remain max-width and viewport-based, so container queries are a complement, not a replacement |
| `text-wrap` (including `balance`) | **Widely available**, "available across browsers since March 2024" | Safe. Worth applying to display and heading roles. Degrades to normal wrapping where unsupported, so there is no failure mode |
| `text-wrap-style` (the `pretty` value) | **Newly available**, since October 2024 | Safe to use because it degrades to normal wrapping. Used on the body role. Do not rely on it to prevent an orphan that would break a layout |
| `:has()` | **Widely available**, "available across browsers since December 2023" | Safe for progressive enhancement. Be cautious using it to drive layout: Breakdance emits selectors unscoped, so a `:has()` rule can match more broadly than intended. Scope it to the component class |

## Needs a check before use

Not verified in this pass. Read the MDN Baseline statement for the feature before relying on it, and record what it said.

| Feature | Why it is tempting | What to confirm |
| --- | --- | --- |
| Container **style** queries | Theming a component from a variable set on an ancestor, without a modifier class | Baseline status, which is more recent than size queries. Until confirmed, use a modifier class — or `set-element-variable-overrides` for a scoped variable flip |
| `subgrid` | Aligning card internals across a row so titles and footers line up | Baseline status. Most of the effect is available now with `margin-top: auto` on a card footer inside a flex column |
| `@layer` | Controlling cascade order explicitly | Baseline status, and more importantly whether it survives the builder's selector registration at all. The builder's own defaults are emitted as bare tag rules outside any layer, so a layer would lose to them. Do not use it to manage the specificity problems described in `platform-constraints.md` — set `color` on the element's own class instead |
| Scroll-driven animations | Scroll-linked effects without JavaScript | Baseline status, and reduced-motion handling. Breakdance has native scroll animations via markers; prefer those |
| `field-sizing` | Textareas that grow with content | Baseline status. `min-height` plus `resize: vertical` is the safe equivalent |

## Features worth reaching for, and what they replace

| Feature | Where it earns its place | What it replaces |
| --- | --- | --- |
| `clamp()` | type scale, section rhythm, container padding | Four breakpoint overrides per role. This is the single largest reduction in responsive CSS available, and the reason a well-built system needs very few media queries |
| `min()` inside `minmax()` | grid and split tracks | A breakpoint override to stop a card overflowing a narrow viewport |
| `repeat(auto-fit, ...)` | grid and split | Device-width breakpoints for column counts. Columns reduce on available room instead |
| `gap` | stack, cluster, grid | Margins on children, which make children non-reusable |
| `:where()` | global focus rule | An importance flag. Zero specificity means a component can override the ring without one |
| `:focus-visible` | global focus rule | `:focus`, which showed a ring on mouse click too |
| `aspect-ratio` | media containers | Padding-ratio hacks |
| `clip-path: inset(50%)` | screen-reader-only utility | The older `clip: rect()` form |
| `accent-color` | checkbox and radio | A fully custom control, which would then need its own keyboard and focus handling |
| `prefers-reduced-motion` | motion tokens | Nothing — it is an accessibility requirement, not a convenience |

## Rule

Prefer a modern feature when it removes a breakpoint override, a wrapper element, or a hack — and when its failure mode is graceful degradation rather than a broken layout. `text-wrap` qualifies. A layout that only works with `subgrid` does not, until its status is confirmed.

Verify by importing and rendering. `preview-post` with `include_css` shows what the builder actually generated; an empty `warnings` array shows the import was accepted. Browser support data does not tell you whether the builder kept your syntax.
