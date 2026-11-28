# Design System Spec

> **Gate 4 deliverable** (`client-workflow/approval-process.md`). The client decides tokens, typography, image approach, and core component behavior.
>
> **Inputs:** approved `creative-brief.md` (Gate 3)
> **Process:** `client-workflow/design-system.md`, `breakdance/global-styles.md`, `breakdance/component-standards.md`
> **Must read before writing any CSS:** `breakdance/platform-constraints.md`
> **Next:** `design-review.md` (Gate 5)

- Company and project:
- Spec date and author:
- Site prefix (`css_prefix` from `site-info`):
- Approval status: proposed / approved / revise — date and approver:

This spec is a translation of the approved creative brief, not a new round of design decisions. Anything here that the brief does not support is a scoped change.

---

## 1 — Before anything is imported

`breakdance/platform-constraints.md` "Before anything is changed". Confirm each, with date:

| Check | Done | Note |
| --- | --- | --- |
| Global Settings exported as a backup | | An import can replace shared configuration |
| Modern Normalize enabled (`advanced.modern_normalize_enabled`) | | Browser default margins otherwise double with gap |
| `css_prefix` read from `site-info`, not invented | | One prefix per site |
| `preview-global-settings-css` reviewed | | Shows the bare-tag rules your CSS must out-specify |
| Breakpoints read from `get-breakpoints`, not from memory | | |

## 2 — Global Settings

Set before tokens. Global Settings own site-wide color and typography; the token layer is the system built on them (`breakdance/global-styles.md` "Build order").

| Setting | Value | Reason |
| --- | --- | --- |
| `colors.background` | | |
| `colors.text` | | |
| `colors.headings` | | |
| `colors.links` | | |
| `typography.heading_font` | | |
| `typography.body_font` | | |

## 3 — Tokens

Define the roles listed in `breakdance/global-styles.md` "Token model". Name by purpose, never by appearance. Record the reason for every value — a token with no reason is a value waiting to drift, and a value carried over from another project has no reason behind it for this client.

The role names below are the standard set. The values are this project's to decide, from the approved creative brief. Add a role only if the brief needs one; remove any the brand does not use.

### Color roles

| Token role | Value | Why this value | Contrast verified against |
| --- | --- | --- | --- |
| `brand-primary` | | | |
| `brand-primary-alt` | | | |
| `brand-accent` | | | |
| `brand-accent-alt` | | | |
| `surface-base` | | | |
| `surface-muted` | | | |
| `surface-raised` | | | |
| `surface-inverse` | | | |
| `text-primary` | | | |
| `text-muted` | | | |
| `text-on-dark` | | | |
| `text-on-accent` | | | |
| `border-subtle` | | | |
| `border-strong` | | | |
| `state-success` / `-warning` / `-error` / `-muted` | | | |

Every text-on-surface pair must be verified, including `text-on-accent` against the accent itself — not against white.

### Typography roles

| Token | Family / value | Role it serves | Tested on |
| --- | --- | --- | --- |
| `font-display` | | | headline, nav, buttons, body, numbers, forms |
| `font-body` | | | |
| Display, H1, H2, H3, lead, body, label, caption sizes | | | |

Use a modest fluid scale rather than many arbitrary sizes (`core/typography.md` "Scale and measure"), and record the reasoning behind the range chosen. One family for both roles is a valid answer when a display face adds no on-brand distinction.

### Spacing, shape, motion, containers

| Token group | Values | Reason for these values |
| --- | --- | --- |
| `space-3xs` → `space-2xl` | | |
| `section-y` | | |
| `radius-sm/md/lg` | | |
| `shadow-sm/md` | | |
| `transition-fast/base` | | |
| `container-max` / `-narrow` / `-pad` | | |

### Imagery and icon direction

- Aspect ratios in use, and why each survives a narrow crop:
- Focal-point intent:
- Icon approach (inline SVG becomes an SVG Icon element — see `breakdance/platform-constraints.md` for how the class moves to the wrapper):
- Alt-text policy for meaningful versus decorative images:

## 4 — Class inventory

Layers and prefixes per `breakdance/global-styles.md` "Class architecture". Every class is built for this project; nothing is imported from a previous one.

| Layer | Prefix | Classes defined | Notes |
| --- | --- | --- | --- |
| Type roles | `t-` | | One per role in `core/typography.md` "Type roles" |
| Layout | `l-` | | Section, container, stack, grid, split, cluster as needed |
| Utilities | `u-` | | Keep short; not a substitute for a component |
| Controls | `c-` | | Button and form classes — build order step 4 |
| Components | `c-` | | Section 5 documents each one |
| States | `is-` / `has-` | | |

## 5 — Components

One entry per component, using the contract in `breakdance/component-standards.md` "Component anatomy". A component with no stated purpose and no stated use condition is not approved.

### [Component name]

- **Purpose** — the problem it solves, and when it should be used:
- **Why it works** — the reasoning, not a restatement of the CSS:
- **Why it is kept** — what degrades without it:
- **Base class:**
- **Parts:**
- **Variants:**
- **States** — hover, focus, expanded, selected, disabled:
- **Content limits** — title length, image ratio, supporting copy:
- **Responsive behavior** — what stacks, reorders, hides, or scales:
- **Tokens required:**
- **Native Breakdance element used:**
- **Custom CSS used, and the documented reason:**

Repeat per component. Nothing becomes a Global Block or library part here — see section 7.

## 6 — Breakdance implementation map

| Layer | What goes here | Entries |
| --- | --- | --- |
| Global Settings | Site-wide color and typography | |
| Variables | Recurring values referenced in component rules | |
| Selector collections | Grouped shared classes | |
| Component classes | Per-client components from section 5 | |
| Global Blocks | Structures that must stay synchronized | |
| Design Library parts | Proven starting patterns, independently editable after insertion | |

Import in dependency order: tokens first, then the type, layout and utility classes that reference them, then controls, then components. A rule imported before the tokens it reads resolves every value to nothing.

**Element choices.** Record the native element behind each pattern (`breakdance/component-standards.md` "Core element choices"). Menus, forms, loops, media, tabs, and accordions use the native element — never a generic container plus code.

| Need | Native element used | If custom code was used, the documented limitation |
| --- | --- | --- |

## 7 — Promotion to Global Block or library part

`breakdance/component-standards.md`: do not make a component global until it has a stable purpose and has been used or reviewed in more than one realistic context.

| Candidate | Contexts used in | Meets the bar? | Global Block or library part — and why that one |
| --- | --- | --- | --- |

Use a **Global Block** when a later change must update every placement. Use a **library part** when it should be a starting structure that becomes independently editable.

## 8 — Design-system page

The rendered catalog of this system in the client's site. Companion deliverable to this spec: the spec is the source of truth for approved decisions, the page is the live reference for them. Full definition, section list, and build rules are in `design-system-page.md` — do not restate the catalog here.

Started once the approved tokens and foundational classes exist, completed during construction, verified at Gate 5.

| Field | Entry |
| --- | --- |
| Page name and URL | |
| Visibility decision | internal / client-facing / public — and the reason |
| Implementation status | not started / in progress / current as of Gate 5 |
| Owner | |
| Last updated | |

### Sections included

| Section | Included | If omitted, why |
| --- | --- | --- |
| 1 Page orientation | | |
| 2 Colors | | |
| 3 Typography | | |
| 4 Layout and spacing | | |
| 5 Controls and interaction | | |
| 6 Components | | |
| 7 Media and decoration | | |
| 8 Responsive behavior | | |
| 9 Class index | | |
| 10 Documented exceptions | | |

A category the site does not use is omitted or marked "not used" with a reason. Nothing is invented to fill a section.

### Class-index coverage

| Check | Entry |
| --- | --- |
| Authored classes registered on the site (`get-css-selectors`) | count |
| Classes represented in the index | count |
| Any registered class not in the index, and why | |
| Headers, footers, templates, and reusable blocks covered | |
| Authored classes distinguished from generated and third-party | |
| Classes marked unsupported, and why | |

### Documented one-off exceptions

Local styling that is intentionally not a class. Recording it prevents it being mistaken for a missing class later.

| Where | What is styled locally | Why it stays local | Revisit when |
| --- | --- | --- | --- |

### Confirmations

| Confirmation | Done |
| --- | --- |
| Every example uses this project's actual approved classes and tokens | |
| No parallel or undocumented values were introduced to style the catalog | |
| Any new reusable class the page required is recorded in section 4 and reviewed like any other | |
| Breakpoints in the responsive section were read from the site, not assumed | |
| Native Breakdance elements used; no custom code where a native element works | |

### Outstanding before Gate 5

| Gap | Owner | Target |
| --- | --- | --- |

## 9 — Accessibility standards

Verified against `research/industry-research/accessibility-wcag-2-2.md`.

| Standard | Commitment | Where it is enforced |
| --- | --- | --- |
| Text contrast | | tokens, verified pairs |
| Non-text contrast | | borders, focus ring |
| Target size (24×24 CSS px minimum) | | controls: 48px floor |
| Visible keyboard focus | | global focus-visible rule |
| Meaning never by color alone | | state patterns pair color with text |
| Reduced motion honored | | motion tokens neutralized |
| Heading hierarchy | | semantic tags in markup |

## 10 — What the client is shown

A focused summary, not an inventory (`client-workflow/design-system.md`): type, color, image direction, core components, and one or two representative page sections.

## 11 — Approval record

| Field | Entry |
| --- | --- |
| Date | |
| Decision | approved / approved with changes / revise |
| Approver | |
| Requested changes | |
| Open items | |

Once approved, this system is the constraint on website construction. New functionality or a reversal of a decision above is a scoped change.

## Review checklist

- Does every token have a stated reason, and no raw value duplicating an existing token?
- Is every contrast pair verified, including on accent and on inverse surfaces?
- Does every component state its purpose, when to use it, variants, states, content limits, and responsive behavior?
- Is a native Breakdance element used wherever one exists?
- Is every use of custom CSS tied to a documented platform limitation?
- Does the inverse section carry explicit heading-color overrides?
- Does every interactive state restate `color`?
- Is every grid track given an explicit minimum?
- Can a builder produce a page from this spec without inventing a decision?
