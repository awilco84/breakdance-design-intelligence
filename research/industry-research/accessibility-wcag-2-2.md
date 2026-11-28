# Accessibility: WCAG 2.2

> **Standing constraint.** Applied at phase 5 of [`../../SKILL.md`](../../SKILL.md) via [`../../client-workflow/design-system.md`](../../client-workflow/design-system.md), recorded in section 9 of [`../../templates/design-system-spec.md`](../../templates/design-system-spec.md), and verified at Gate 5 in section 5 of [`../../templates/design-review.md`](../../templates/design-review.md).
>
> **Satisfied through:** the token roles and control classes built per client at Gate 4 — see [`../../breakdance/global-styles.md`](../../breakdance/global-styles.md) "Token model"

**Source:** W3C, *Web Content Accessibility Guidelines (WCAG) 2.2*, W3C Recommendation — <https://www.w3.org/TR/WCAG22/>, and the W3C *Understanding WCAG 2.2* notes. Verified 2026-11-28.
**Confidence:** high — normative text quoted from the specification itself.
**Limitation:** this note covers what the criteria require and where a design system can settle them. It is not a conformance audit, and a conforming system does not make a built site conformant. Content-level criteria — alt text, heading order, link purpose, form labels — depend on what the build puts on the page.

## Why this note exists

Accessibility work fails most often by arriving late, as a remediation pass after the design is approved. Most of what WCAG 2.2 asks for is cheaper to satisfy as a token and a control default than as a fix: a focus ring, a target floor, a contrast pair, a reduced-motion rule. Those belong in the token and control layer, decided once at Gate 4.

The rest cannot be solved by a stylesheet and has to be checked per page. This note separates the two.

## What changed in 2.2

WCAG 2.2 adds nine success criteria to 2.1 and removes one. Everything in 2.0 and 2.1 still applies — 2.2 is additive apart from the removal.

| Criterion | Level | Requirement |
| --- | --- | --- |
| 2.4.11 Focus Not Obscured (Minimum) | AA | A component receiving keyboard focus is not *entirely* hidden by author-created content |
| 2.4.12 Focus Not Obscured (Enhanced) | AAA | No part of the focused component is hidden |
| 2.4.13 Focus Appearance | AAA | The focus indicator is at least as large as a 2 CSS px perimeter of the component, at 3:1 contrast between focused and unfocused states |
| 2.5.7 Dragging Movements | AA | Any dragging action has a single-pointer alternative, unless dragging is essential |
| 2.5.8 Target Size (Minimum) | AA | Pointer targets are at least 24 by 24 CSS px, subject to five exceptions |
| 3.2.6 Consistent Help | A | Help mechanisms appear in the same relative order across pages |
| 3.3.7 Redundant Entry | A | Information already given is not asked for again in the same process |
| 3.3.8 Accessible Authentication (Minimum) | AA | No cognitive function test unless an alternative or mechanism exists |
| 3.3.9 Accessible Authentication (Enhanced) | AAA | No cognitive function test at all |

**Removed:** 4.1.1 Parsing, now obsolete. Do not cite it.

## The criteria a design system can settle

### 2.5.8 Target Size (Minimum) — AA

Normative: *"The size of the target for pointer inputs is at least 24 by 24 CSS pixels, except when:"*

| Exception | Normative text |
| --- | --- |
| Spacing | Undersized targets are positioned so that a 24 CSS px diameter circle centred on each bounding box does not intersect another target or another undersized target's circle |
| Equivalent | The function is achievable through a different control on the same page that does meet the criterion |
| Inline | The target is in a sentence, or its size is constrained by the line-height of non-target text |
| User agent control | The size is determined by the user agent and not modified by the author |
| Essential | A particular presentation is essential or legally required |

**How to satisfy it.** Set a minimum height on the button and input classes comfortably above the 24px floor, and when reducing them at the smallest breakpoint reduce padding rather than the floor. Give checkbox and radio rows a minimum height too - the control itself is usually smaller than the target needs to be.

**What still needs checking per build.** Icon-only controls, close buttons, pagination, social icons, tightly spaced footer links, and map or calendar controls. A link inside a paragraph is covered by the Inline exception and does not need enlarging.

### 2.4.11 Focus Not Obscured (Minimum) — AA

Normative: *"When a user interface component receives keyboard focus, the component is not entirely hidden due to author-created content."*

**The common failure is a sticky header.** Tabbing to a control near the top of the viewport scrolls it under the sticky bar, which hides it entirely. A sticky header is a design decision that creates a conformance obligation.

**Mitigation.** `scroll-padding-top` on the scroll container, matched to the header height, keeps the focused element clear. Verify by tabbing, not by inspecting CSS. Any pattern with a sticky header must state this in its responsive notes.

### 2.4.13 Focus Appearance — AAA

Normative: the focus indicator must be *"at least as large as the area of a 2 CSS pixel thick perimeter of the unfocused component"* and have *"a contrast ratio of at least 3:1 between the same pixels in the focused and unfocused states."*

AAA, so not required for AA conformance — but the cost of meeting it is one global rule, so it is usually worth meeting. An outline thicker than 2px with a small offset clears the perimeter requirement. Whatever colour the ring uses must be verified at 3:1 against every surface it appears on.

**This is the token check that is most often missed:** the ring is drawn in the brand accent, so an accent that only contrasts well against the page surface may fail inside an inverse section.

### 2.5.7 Dragging Movements — AA

Any functionality operated by dragging must also work with a single pointer without dragging. Relevant to carousels with drag-only navigation, range sliders without typed input, drag-to-reorder, and map panning. Breakdance's native elements generally provide alternatives; a custom-coded interaction generally does not, which is another reason the implementation hierarchy prefers native elements.

### 3.3.7 Redundant Entry — A

Level A, and easy to fail on a multi-step enquiry or checkout that re-asks for a name or address already given. Auto-populate, or make the earlier value available for selection. Exception: re-entry for security confirmation.

### 3.2.6 Consistent Help — A

If a help mechanism exists — a phone number, a contact link, live chat — it appears in the same relative order on every page that has it. This is a navigation and global-block decision, not a styling one.

## Carried forward from 2.1 and 2.0

Not new, still the most common real failures:

| Requirement | Level | Settled in the system | Per-build check |
| --- | --- | --- | --- |
| 1.4.3 Contrast (Minimum) — 4.5:1 body, 3:1 large text | AA | Text and surface token roles, defined as verified pairs | Verify every pair, including on accent and inverse surfaces |
| 1.4.11 Non-text Contrast — 3:1 | AA | Border and focus-ring token roles | Input rest borders, icon-only controls, chart and state colours |
| 1.4.1 Use of Color | A | State classes that pair colour with text or an icon | Links in body copy, validation, availability states |
| 2.1.1 Keyboard | A | Native Breakdance elements wherever they exist | Menus, accordions, tabs, popups |
| 2.4.7 Focus Visible | AA | One global focus-visible rule, written at zero specificity so components can override without an importance flag | That no component overrode it |
| 1.4.4 Resize Text — 200% | AA | `rem` sizing and fluid clamps in the type scale | No fixed heights on text-bearing areas; no clipped content at 200% |
| 1.4.10 Reflow — 320 CSS px | AA | Grid tracks given explicit minimums | No horizontal scroll at phone-portrait width |
| 1.4.12 Text Spacing | AA | Line-height and reading measure set in the type roles | Content does not clip when spacing is overridden |
| 2.3.3 Animation from Interactions | AAA | Motion tokens neutralised under a reduced-motion query | Scroll-triggered entrance animations added via markers |
| 1.1.1 Non-text Content | A | — | Alt text: meaningful images described, decorative ones empty |
| 1.3.1 Info and Relationships | A | — | Semantic tags, heading order, one `main`, lists as lists |
| 2.4.6 Headings and Labels | AA | — | Descriptive headings; visible labels, never a placeholder as the label |
| 3.3.1 / 3.3.3 Error Identification and Suggestion | A | An error class that states the problem in text, not only in colour | Errors named in text and tied to their field |

## Design decisions that create an obligation

Worth naming at Gate 3, before they are approved, rather than discovering at Gate 5:

| Decision | Obligation it creates |
| --- | --- |
| Sticky header | 2.4.11 — focused controls must not scroll under it |
| Dark sections | Every text and focus pair re-verified against the inverse surface |
| Icon-only controls | 2.5.8 target size, plus an accessible name |
| Carousel or slider | 2.5.7 single-pointer alternative, keyboard operation, pause control |
| Scroll-triggered animation | 2.3.3 and reduced-motion handling |
| Multi-step form | 3.3.7 redundant entry |
| Hover-revealed content | Keyboard and touch equivalent; nothing essential behind hover |
| Low-contrast brand palette | May be unusable as text; resolve at token level, not per component |
