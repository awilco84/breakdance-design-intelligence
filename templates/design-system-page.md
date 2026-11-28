# Design System Page

> **Canonical definition of the rendered design-system catalog.** This is the only file that carries the full section list and review detail; everything else links here.
>
> **Companion to:** `design-system-spec.md` — the spec records approved decisions and the implementation map; this page renders them
> **Started at:** phase 5 of `../SKILL.md`, once approved tokens and foundational classes exist in the site
> **Completed during:** phase 6, `../client-workflow/website-construction.md`
> **Verified at:** Gate 5, section 7 of `design-review.md`
> **Platform rules:** `../breakdance/platform-constraints.md` · **Class architecture:** `../breakdance/global-styles.md` · **Component contract:** `../breakdance/component-standards.md`

## What this is

A page in the client's own Breakdance site that renders the design system actually implemented there: tokens, type roles, layout structures, controls, components, states, and an index of every authored class. A site owner or a future builder opens it and can answer:

- Which classes and tokens should I use?
- What does each one look like on this site?
- Which component or state fits this content?
- How does it behave at smaller widths, and with a keyboard?
- Is this an approved reusable pattern, or a documented exception?

## What it is not

**Not the source of truth.** `design-system-spec.md` holds the approved decisions and the reasoning. This page is a consumer of the system, exactly like any other page on the site.

**Not a second set of styles.** Every example is built from the site's real Global Settings, variables, selector collections, and component classes. If an example needs a value, that value is already a token. If it needs a class, that class is already in the spec. A catalog styled with its own private values documents nothing and silently becomes a third system to maintain.

**Not a showcase.** It contains what the site uses. Nothing is added to make a section look complete.

**Not screenshots.** A screenshot stops being true the moment a token changes. Everything here is live.

## Build rules

- Use native Breakdance elements and the existing platform constraints. No custom code where a native element works.
- Reuse the project's approved classes in every example. If the page genuinely needs a new reusable class — a label, a swatch wrapper, a spec row — add it to the spec and review it like any other class. It is part of the system, not an exception to it.
- Read breakpoint values from the site with `get-breakpoints`. Never type remembered values.
- Read the class list from the site with `get-css-selectors`, and the prefix with `site-info`. The index is derived from what is registered, not from memory.
- Use representative sample content, not lorem ipsum. A card with real-length text reveals what a card with placeholder text hides.
- Prefer one strong example per class or component over many near-duplicates. A page too long to scan is a page nobody opens.

## Visibility

Keep it on staging by default. Do not link it in public navigation or publish it to the live site without a decision.

Record the decision in `design-system-spec.md` as one of:

| Visibility | Means |
| --- | --- |
| Internal | Staging or password-protected; build and maintenance reference only |
| Client-facing | The client can reach it; excluded from search and sitemap; not in public navigation |
| Public | Published and indexable. Requires an explicit reason and the client's agreement |

## Sections

Include a section when the client's system actually has that category. Omit the rest, or mark them **not used** with a one-line reason. Do not invent tokens, classes, or components to fill a section.

### 1. Page orientation

What the catalog is for and who should use it. Site or project name, last-updated date, and status (in progress / current as of Gate 5 / superseded). One line stating that the examples demonstrate the site's approved styles and are not decoration.

### 2. Colors

- Every color token in use: role, token name, rendered swatch, and value.
- The text-on-surface combinations the site actually relies on, each with its measured contrast result.
- State colors and any meaningful border colors.
- Where a state is shown, it carries text or an icon as well as color. Color is never the only signal.

### 3. Typography

- Every approved type role in use: display, heading levels, body, lead, label, caption, button, and any special role.
- Each with its class or token name and a realistic sample.
- The chosen fonts on real content: a long heading and a short one, body copy, numbers, button labels, and form labels.
- Line length, line height, and fluid or responsive behavior where it helps.

### 4. Layout and spacing

- Containers and widths, section spacing, grids, stacks, clusters, and the spacing tokens in use.
- Shown visually and labeled, so the rule is legible rather than described.
- If the site has a rule such as "no hand-typed spacing value outside this scale", state it here.

### 5. Controls and interaction

- Buttons and links, including primary and secondary treatments.
- Forms and fields: labels, helper text, error, disabled, and focus states as applicable.
- Navigation and any other interactive pattern the site uses.
- Hover, focus, active, selected, expanded, disabled, and error states shown wherever they exist. Keyboard focus must be visible on every one.

### 6. Components

- Every reusable component class the site uses — cards, proof blocks, CTAs, accordions, testimonials, pricing, feature layouts, and so on.
- Each with realistic content, its base class and modifiers, and any usage notes that matter.
- The native Breakdance element or element pattern behind it, where that helps someone maintain it.
- No decorative components that are not part of the approved system.

### 7. Media and decoration

- Image ratios, crop and focal-point behavior, icon treatment, borders, shadows, radii, and motion patterns the site actually uses.
- Where motion exists, show its reduced-motion behavior.
- Where imagery is still pending, show the interim treatment and say so.

### 8. Responsive behavior

- Meaningful examples at the project's real Breakdance breakpoints, read from the site.
- Layout, typography, navigation, component arrangement, and image crop changes.
- Enough to show the intent, not an exhaustive matrix.

### 9. Class index

A searchable or clearly grouped index of every authored reusable class the site uses.

Group by role, consistent with `../breakdance/global-styles.md` "Class architecture": type, layout, utilities, controls, components, states.

| Column | Content |
| --- | --- |
| Class | The exact class name, prefix included |
| Purpose | What it is for, and when to use it |
| Used in | Pages, templates, headers, footers, reusable blocks |
| Variants and states | Modifiers and interaction states |
| Example | A live example, or a link to the one above |

Required coverage:

- Classes used in headers, footers, templates, and reusable blocks — not only the page body.
- Authored classes distinguished from Breakdance-generated and third-party classes. Do not document generated classes as supported patterns.
- Classes that exist but should not be reused — build scaffolding, a deprecated pattern awaiting removal — marked clearly as unsupported rather than silently listed.

### 10. Documented exceptions

Intentional one-off local styling, with the reason it stays local.

| Where | What is styled locally | Why it is not a class | Revisit when |
| --- | --- | --- | --- |

A content-driven exception — a uniquely cropped image, a single layout adjustment — is legitimate and `../breakdance/global-styles.md` allows it. Recording it is what keeps it from being mistaken for a missing class later. Do not pretend every one-off has a reusable class, and do not promote a one-off to a class just to make the index look complete.

## Keeping it in sync

The catalog is only useful while it is true. Treat it as part of the system, not documentation written afterwards.

- When a class, component, token, or meaningful state is added or changed, update the page and the class index in the same pass.
- When a class is retired, remove it from the index or mark it unsupported. A stale entry is worse than a missing one, because it will be reused.
- Before Gate 5, reconcile the index against `get-css-selectors`. Anything registered on the site and not in the index is either missing from the catalog or should not exist.
- Changing a class means re-importing its complete rule, not patching it. See `../breakdance/platform-constraints.md`, "Importing CSS replaces, it does not patch".

## Temporary build states

During construction the page will be incomplete, and that is expected. Mark the state rather than leaving a section looking finished:

| State | Mark it |
| --- | --- |
| Section not yet built | **In progress** with what is outstanding |
| Category the site does not use | **Not used**, with a one-line reason |
| Pattern built but not yet approved | **Pending review** — do not present as an approved pattern |
| Class present but not for reuse | **Unsupported** — scaffolding or deprecated |

## Review

Gate 4 approves the system specification and a representative preview. Gate 5 verifies that this rendered catalog matches the implementation and covers the classes actually used. The checklist is section 7 of `design-review.md`.

Anything found here that would change an approved Gate 3 or Gate 4 decision goes back through change control in `../client-workflow/approval-process.md`. It is not absorbed into the catalog.
