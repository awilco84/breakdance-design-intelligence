# Approval Process

> **Gate definitions for the whole process.** The phase sequence is in [`../SKILL.md`](../SKILL.md).
>
> Each gate has a deliverable template: Gate 1 [`../templates/client-research.md`](../templates/client-research.md) - Gate 2 [`brand-analysis.md`](brand-analysis.md) - Gate 3 [`../templates/creative-brief.md`](../templates/creative-brief.md) - Gate 4 [`../templates/design-system-spec.md`](../templates/design-system-spec.md) - Gates 5 and 6 [`../templates/design-review.md`](../templates/design-review.md)

## Goal

Ask for decisions at the moments when client feedback is most useful. Do not ask for a blanket approval after every small implementation step.

## Decision gates

| Gate | Client decides | Deliverable |
| --- | --- | --- |
| 1. Current state | That the recorded goals, audience, offer, scope, and facts are correct | Research summary |
| 2. Brand platform | What to retain, refine, or replace | Brand analysis |
| 3. Creative direction | Visual territory, content priority, proof, and conversion approach | Direction summary |
| 4. Design system | Tokens, typography, image approach, and core component behavior | System specification and representative preview |
| 5. Build review | Page content, layout, functionality, and responsive behavior | Staging site review, including the rendered design-system page |
| 6. Launch | Final readiness and ownership | Launch checklist and handoff |

### What each gate does and does not settle

**Gate 1 validates project facts and scope.** The client confirms that the business, offer, audience, geography, goals, and constraints are recorded correctly, and that the scope is right. It approves nothing about how the site will look or read. Research informs a direction; it never approves one — see `research-process.md`.

**Gate 4 approves the system specification and a representative preview**, not a finished catalog. The rendered design-system page is still being built at that point.

**Gate 5 finds, fixes, and records.** Issues are logged with a severity and an owner in `../templates/design-review.md`, then fixed. Gate 5 is not a launch decision.

**Gate 6 rechecks readiness after those fixes land.** It re-runs the breakpoint, focus, alt-text, forms, links, and conversion-path checks against the corrected build, closes or explicitly accepts every outstanding item, and records ownership. A clean Gate 5 does not carry forward to Gate 6 — the build changed in between, which is the reason for the recheck.

## Feedback rules

Ask the client to tie feedback to the visitor, business goal, clarity, credibility, or brand fit. Capture requested changes in one place, identify whether they alter an approved decision, and explain any impact on scope or timeline before implementing a major pivot.

## Approval record

At each gate, record the date, decision, approver, requested changes, and open items. A clear record protects the client’s intent and prevents the project from reopening earlier decisions without a reason.

## Change control

Small refinements can stay within the current phase. New pages, a new visual direction, new functionality, or reversal of an approved decision should be treated as a scoped change—not silently absorbed into production.
