# Creative Brief

> **Gate 3 deliverable** (`client-workflow/approval-process.md`). The client decides visual territory, content priority, proof approach, and conversion approach.
>
> **Inputs:** `client-research.md` (Gate 1), brand platform (Gate 2), `design-analysis.md`
> **Process:** `client-workflow/creative-direction.md`, review loop per `breakdance/mcp-instructions.md`
> **Next:** `design-system-spec.md` (Gate 4)

- Company and project:
- Brief date and author:
- Approval status: proposed / approved / revise — date and approver:

---

## Part 1 — Review packet

This is the shared packet given to **both** reviewing models, unchanged. `SKILL.md` requires both to receive the same brief and the same scoped question; different packets produce incomparable answers.

Keep it compact. Mark each line **Observed**, **Client-stated**, **Corroborated**, or **Assumption** — the evidence labels from `templates/gemini-client-research-prompt.md`. Do not send private client detail beyond what the tool and the client agreement allow.

| Field | Content | Evidence label |
| --- | --- | --- |
| Company and offer | | |
| Audience and location | | |
| Primary conversion action | | |
| Business goal | | |
| Brand cues to retain | | |
| Differentiators | | |
| Proof available | | |
| Customer hesitations | | |
| Competitor context | | |
| Constraints (voice, accessibility, compliance, timeline) | | |

**The scoped question put to both models:**

> [One specific decision. "Visual territory for this audience", "page structure for the primary action", "proof strategy". Not "design us a system".]

**Known gaps carried into review:**

- Gap — why it matters — how it will be validated:

---

## Part 2 — Recommended direction

One direction. Add an alternative only where it represents a genuine business choice the client should make, not to hedge (`client-workflow/creative-direction.md`).

### Positioning and intended visitor feeling

### Content hierarchy and page-reading experience

- What the visitor must understand first:
- What earns the next scroll:
- Where proof sits relative to each claim:
- Where the primary action appears:

### Typography character

Roles, not font names alone. Confirm the choice was tested on the real headline, navigation, buttons, body copy, numbers, and forms (`core/typography.md`) — not chosen from a mood board.

### Imagery and art direction

- What exists and is usable:
- What must be commissioned or replaced:
- Treatment, crop, and focal-point intent:
- Interim approach if photography is pending:

### Color, surface, shape, spacing, motion

State these as roles that will become tokens, so Gate 4 is a translation rather than a new decision. Role names map to `breakdance/global-styles.md` "Token model".

### Proof and CTA strategy

- Primary action, stated in the words the page will use:
- Secondary action, and how it stays visibly quieter:
- Which proof supports which claim:

### Patterns to use, and patterns to avoid

Explain relevance. `client-workflow/creative-direction.md` forbids presenting mood imagery without saying what will change in the website experience and why it helps the audience.

### Accessibility and responsive intent

Commitments made here, verified at Gate 5 against `research/industry-research/accessibility-wcag-2-2.md`.

---

## Part 3 — Cross-model review record

Run per `SKILL.md` "Cross-model review loop" and `breakdance/mcp-instructions.md`. Record only what a model actually returned. **Never label an internal draft as Gemini or Claude feedback.** If a model was unavailable, write "unavailable — internal critique substituted" and say so in the synthesis.

### Pattern and opportunity pass

Reviewer and date — availability: available / unavailable, internal critique substituted:

| Observation returned | Evidence it cited | Holds up against the brief? | Response |
| --- | --- | --- | --- |

### Strategic challenge pass

Reviewer and date — availability:

Ask for prioritized objections and fixes, not an unranked idea list.

| Objection | Priority | Valid against evidence? | Response |
| --- | --- | --- | --- |

### Synthesis

Resolve disagreements with reasoning. Do not average outputs and do not take a vote (`breakdance/mcp-instructions.md`).

| Decision | Evidence | Chosen approach | Reason |
| --- | --- | --- | --- |

### Adopted, rejected, deferred

Required by `SKILL.md`. This is what stops a settled question being reopened without new evidence.

| Idea | Source | Adopted / rejected / deferred | Reason |
| --- | --- | --- | --- |

---

## Part 4 — Approval record

`client-workflow/approval-process.md` requires date, decision, approver, requested changes, and open items at every gate.

| Field | Entry |
| --- | --- |
| Date | |
| Decision | approved / approved with changes / revise |
| Approver | |
| Requested changes | |
| Open items | |

**Change control.** Once approved, this brief is the constraint on Gate 4 and Gate 5. A new visual direction, or reversal of a decision recorded above, is a scoped change — not something absorbed silently into production.

## Before presenting

- Is there one recommended direction, with alternatives only where the client genuinely must choose?
- Does every major decision trace to evidence or a stated business goal?
- Are observations, client claims, and assumptions still distinguishable?
- Is the primary action stated in the words the page will use?
- Does the client understand what will change in the visitor's experience and why it helps?
- Is every model's contribution attributed to what it actually returned?
