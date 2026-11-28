# Design Review

> **Gate 5 and Gate 6 deliverable** (`client-workflow/approval-process.md`). The client reviews page content, layout, functionality, and responsive behavior at Gate 5, then final readiness and ownership at Gate 6.
>
> **Inputs:** approved `design-system-spec.md` (Gate 4), the built staging site
> **Process:** `client-workflow/website-construction.md`, `breakdance/responsive-standards.md`, `breakdance/component-standards.md`
> **Constraints:** `breakdance/platform-constraints.md`, `research/industry-research/accessibility-wcag-2-2.md`
> **Next:** launch, or a scoped change back to the gate that owns the decision

- Company and project:
- Review date, reviewer, and staging URL:
- Build reviewed against: `design-system-spec.md` dated:

Record what is actually true. `client-workflow/website-construction.md`: record unresolved issues explicitly rather than hiding them in last-minute exceptions.

---

## 1 — Page review

One block per page. Assess against the page's own job, not against taste.

### [Page name] — primary visitor question: [ ] — primary action: [ ]

| Check | Finding | Severity | Action | Owner |
| --- | --- | --- | --- | --- |
| Opening screen answers what the business does, why to trust it, what to do next (`core/design-philosophy.md`) | | | | |
| One primary action, visually and verbally consistent | | | | |
| Proof sits next to the claim it supports | | | | |
| Message survives a five-second scan of headings and labels | | | | |
| Intended first / second / third read is obvious | | | | |
| Real content in place — not placeholder copy | | | | |
| Heading hierarchy is correct and semantic | | | | |
| Reading order makes sense before any columns appear | | | | |

Severity: blocker / major / minor. Blockers to understanding, trust, accessibility, and the primary conversion path are fixed before decorative refinements (`client-workflow/design-analysis.md` "Set priorities").

## 2 — System compliance

The review that keeps the system from quietly dissolving. `breakdance/global-styles.md` "Local styling audit".

| Check | Result | Offending page or element | Promote to |
| --- | --- | --- | --- |
| No repeated local color, typography, spacing, border, shadow, or interaction | | | token / preset / class |
| No page-specific class names | | | role-named class |
| No long utility chains substituting for a component | | | component class |
| No raw value where an approved token exists | | | existing token |
| Responsive changes live on the component's selector, not on each instance | | | selector |
| Every custom CSS block has a documented platform limitation | | | native element |
| Native elements used for menus, forms, loops, media, tabs, accordions | | | native element |

Anything repeated is promoted before launch, not after.

## 3 — Component review

Per component added during the build. `breakdance/component-standards.md` "Component review".

| Component | Approved tokens and shared classes | Native element | Clean semantics | Works with realistic content | Works at all breakpoints | No unexplained local styling | Name, purpose, variants understandable |
| --- | --- | --- | --- | --- | --- | --- | --- |

**Promotion decisions.** A component becomes global only after a stable purpose and use or review in more than one realistic context.

| Component | Contexts used | Promote now / keep local / defer | Reason |
| --- | --- | --- | --- |

## 4 — Responsive sweep

Every page and every reusable component, at every breakpoint from `get-breakpoints`. `breakdance/responsive-standards.md` "Pre-launch checks".

| Width | No horizontal overflow | Message order and heading wraps | Nav and primary CTA reachable | Grid collapse and spacing | Image focal points | Text size and tap targets |
| --- | --- | --- | --- | --- | --- | --- |
| Phone portrait (≤479) | | | | | | |
| Phone landscape (≤767) | | | | | | |
| Tablet portrait (≤1023) | | | | | | |
| Tablet landscape (≤1119) | | | | | | |
| Desktop (base) | | | | | | |
| Wide desktop | | | | | | |

Issues found:

| Width | Page or component | Issue | Fix — and whether it belongs on the selector or is a genuine content exception |
| --- | --- | --- | --- |

## 5 — Accessibility check

Scope honestly. `templates/client-research.md`: do not describe a full audit unless one was performed. State the method used.

Method: [manual keyboard pass / contrast calculation / automated tool and its name / full audit]

| Criterion | Check | Result | Fix |
| --- | --- | --- | --- |
| Text contrast | Body and headings on every surface | | |
| Non-text contrast | Borders, focus ring, input rest state | | |
| 2.5.8 Target size | Pointer targets 24×24 CSS px minimum, or the spacing exception met | | |
| Visible keyboard focus | Every interactive element, including inside dark sections | | |
| 2.4.11 Focus not obscured | Sticky header does not hide the focused element | | |
| Keyboard operation | Menus, accordions, tabs, forms, popups | | |
| No hover-only essential content | | | |
| 2.5.7 Dragging movements | Any drag interaction has a single-pointer alternative | | |
| Meaning not by color alone | States, validation, links in body copy | | |
| Alt text | Meaningful images described; decorative ones empty | | |
| Reduced motion | Entrance animations and transitions honor the preference | | |
| 3.3.7 Redundant entry | Forms do not re-ask for information already given | | |
| Zoom to 200% | No loss of content or function | | |

Detail in `research/industry-research/accessibility-wcag-2-2.md`.

## 6 — Build integrity

Platform-level checks from `breakdance/platform-constraints.md`.

| Check | Result |
| --- | --- |
| `preview-post` renders every page, `warnings` empty | |
| No duplicated section from re-running `html-to-page` instead of editing | |
| Every optional bound image has a display condition, not a CSS hide | |
| No at-font-face, at-import, or link tag added for fonts | |
| No hand-imported tag-level reset | |
| No importance flags except for unavoidable third-party markup | |
| Lists used for nav or layout set `list-style: none` on their class | |
| No bare single-fraction grid track | |
| Forms submit, and submissions arrive where the client expects | |
| Links and navigation resolve, including in header and footer | |
| Page load behavior acceptable on a slow connection | |

## 7 — Design-system page

Gate 4 approved the specification and a representative preview. This is where the rendered catalog is verified against what was actually built. Definition, section list, and build rules: `design-system-page.md`. Spec record: section 8 of `design-system-spec.md`.

Page URL: ______  ·  Visibility decided as: internal / client-facing / public

| Check | Result | Finding | Action |
| --- | --- | --- | --- |
| Page renders on staging and matches the approved spec | | | |
| Every authored reusable class used across pages, headers, footers, templates, and reusable blocks appears in the index, or is explicitly accounted for | | | |
| Index reconciled against `get-css-selectors` — nothing registered is unlisted and unexplained | | | |
| Each listed class has an accurate purpose and a working example | | | |
| Components shown with realistic content, relevant variants, and interaction states | | | |
| Keyboard focus visible on every interactive example | | | |
| Responsive examples use the site's real breakpoints, read from the site, and remain usable | | | |
| No undocumented styling system, parallel values, or unsupported components introduced to build the catalog | | | |
| Any new reusable class the page required is in the spec and reviewed like any other | | | |
| Intentional one-off exceptions recorded, with the reason each stays local | | | |
| Classes not for reuse marked unsupported rather than silently listed | | | |
| Authored classes distinguished from Breakdance-generated and third-party classes | | | |
| Temporary build states marked, not left looking finished | | | |
| The visibility decision is followed — not linked in public navigation or published without a reason | | | |

### Omissions and mismatches

| Item | Omission / mismatch / unresolved | Severity | Action | Owner |
| --- | --- | --- | --- | --- |

A category the site does not use is a legitimate omission when marked "not used" with a reason. A category the site does use and the catalog lacks is a finding.

Anything here that would change an approved Gate 3 or Gate 4 decision goes through change control in `../client-workflow/approval-process.md`, recorded in section 9 below. It is not absorbed into the catalog.

## 8 — Open items at review

| Item | Severity | Owner | Blocks launch? | Target date |
| --- | --- | --- | --- | --- |

## 9 — Change requests

Tie each to the visitor, business goal, clarity, credibility, or brand fit (`client-workflow/approval-process.md` "Feedback rules"). Identify whether it alters an approved decision before implementing.

| Request | Tied to | Alters an approved decision? | Gate that owns it | Scope or timeline impact | Decision |
| --- | --- | --- | --- | --- | --- |

A request that reverses a Gate 3 or Gate 4 decision goes back to that gate. It is not absorbed into production.

## 10 — Gate 5 approval record

| Field | Entry |
| --- | --- |
| Date | |
| Decision | approved / approved with changes / revise |
| Approver | |
| Requested changes | |
| Open items | |

## 11 — Gate 6 launch readiness

| Check | Result | Note |
| --- | --- | --- |
| All launch-blocking items closed | | |
| Every target breakpoint re-checked after final fixes | | |
| Keyboard focus, alt text, heading hierarchy confirmed | | |
| Forms, links, navigation, primary conversion path confirmed | | |
| Analytics or conversion tracking in place and verified | | |
| Redirects and existing URLs preserved | | |
| Backup taken, and Global Settings exported | | |
| Client knows how to edit content without breaking the system | | |
| Global Blocks documented — what changes everywhere when edited | | |
| Ownership and handoff recorded | | |

### Known and accepted at launch

Anything shipping unresolved, stated plainly rather than omitted.

| Item | Why accepted | Revisit when |
| --- | --- | --- |

### Gate 6 approval record

| Field | Entry |
| --- | --- |
| Date | |
| Decision | |
| Approver | |
| Open items carried past launch | |
