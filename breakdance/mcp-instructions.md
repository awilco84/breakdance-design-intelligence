# AI Collaboration Instructions

> **The review loop for phase 4 of [`../SKILL.md`](../SKILL.md)** - Gate 3, Creative direction.
>
> **Inputs:** `client-research.md` and `design-analysis.md` from [`../client-workflow/design-analysis.md`](../client-workflow/design-analysis.md)
> **Packet and record:** Parts 1 and 3 of [`../templates/creative-brief.md`](../templates/creative-brief.md)
> **Hands off to:** [`../client-workflow/design-system.md`](../client-workflow/design-system.md) (phase 5), via [`global-styles.md`](global-styles.md) and [`component-standards.md`](component-standards.md)

## Role

Use AI collaboration to pressure-test a company-specific design direction, not to mass-produce generic style ideas. The company-status Markdown file in the client project is the briefing source for every review.

## Before asking another model

Prepare a compact review packet from the company brief:

- Company, offer, audience, location, and primary conversion goal
- Current media-presence observations, with links or asset references when available
- Existing brand assets and elements that should be retained
- Key differentiators, proof, customer hesitations, and competitor context
- The decision to be made: visual territory, type direction, page structure, proof strategy, component plan, or another specific question

Separate known facts from working assumptions. Do not send private client details beyond what is appropriate for the tool and the client agreement.

## Gemini pass: pattern and opportunity review

Ask Gemini to analyze the current presence and identify:

- Signals that already feel authentic and worth retaining
- Inconsistencies or gaps that weaken credibility
- Audience and market cues implied by the content
- Opportunities for a more distinct, usable visual direction

Request observations tied to supplied evidence. Avoid prompts that ask for a complete finished design system without context.

## Claude pass: strategic challenge review

Give Claude the company brief, Gemini’s evidence-based observations, and the emerging direction. Ask it to challenge:

- Whether the direction is distinctive but credible for the company
- Whether the hierarchy, content flow, and proof support conversion
- Whether the system can be implemented with native Breakdance elements and shared classes
- Accessibility, responsive, maintenance, and over-design risks

Ask for prioritized objections and fixes, not an unranked list of ideas.

## Synthesis

Use the evidence and both reviews to create one recommendation. For every major decision, document:

| Decision | Evidence | Chosen approach | Reason |
| --- | --- | --- | --- |
| Example: primary visual tone | Existing photography, customer language | Warm editorial restraint | Preserves credibility while improving differentiation |

Do not average competing model outputs. Make an explicit design judgment. Keep alternatives only when they represent viable choices the client should decide between.

## Handoff to the design system

Translate approved decisions into:

1. Brand tokens in Breakdance Global Settings and variables
2. Class-based selector collections for layout and components
3. Native Breakdance element patterns
4. Shared Global Blocks and reusable library parts
5. Responsive and accessibility rules

If a model or external service is unavailable, do the equivalent internal review and say so plainly. Never attribute a conclusion to Gemini or Claude unless it came from that model’s actual response.
