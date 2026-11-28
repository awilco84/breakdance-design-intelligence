# Research

> **Standing constraints referenced at every phase of [`../SKILL.md`](../SKILL.md).** Consulted most heavily at phase 5 ([`../client-workflow/design-system.md`](../client-workflow/design-system.md)) and verified at Gate 5 ([`../templates/design-review.md`](../templates/design-review.md)).

## What belongs here

Durable, verifiable constraints on what a website must do and what the platform can do — the things that would otherwise be re-derived on every project and occasionally got wrong.

A note earns a place here only if it passes both tests:

1. **It improves the ability to build a good site in one pass.** Not interesting; useful at a specific decision point.
2. **It is not client-specific.** Nothing about any company, its audience, its market, or its assets.

Every note must cite primary or reputable sources with access dates, state its confidence and limitations, and name the rule or file it justifies. The evidence discipline in [`../templates/gemini-client-research-prompt.md`](../templates/gemini-client-research-prompt.md) applies here in full.

## What does not belong here

| Not here | Why | Where it goes |
| --- | --- | --- |
| Client research, analysis, or brand material | Client-specific | The client's project folder |
| Competitor and market findings | Client-specific, and they expire | `client-research.md` in the client project |
| Trend round-ups and award-site galleries | `../core/design-philosophy.md` sets brand before trend. A pattern earns use by fitting a client's position, not by being current | Nowhere. If a current pattern is relevant to one client, it is evidence in that client's research |
| Section pattern catalogues | A pattern needs a stable purpose and use in more than one realistic context before it generalises (`../breakdance/component-standards.md`) | The client's site, then a promotion decision at Gate 5 |
| Statistics without a traceable primary source | Unverifiable figures circulate widely in design writing. The skill's own rules forbid passing them on as fact | Excluded, or recorded as unverified with the claim labelled |

The empty subfolders are intentional. `design-patterns/`, `award-winning-sites/`, and `design-analysis/` stay empty unless something arrives that passes both tests above — pattern and market research is a per-client research deliverable, and a design analysis is always client-specific.

## Current notes

| Note | Answers | Used at |
| --- | --- | --- |
| [`industry-research/accessibility-wcag-2-2.md`](industry-research/accessibility-wcag-2-2.md) | What a site must satisfy, which parts a design system settles once, and which must be checked per page | Phase 5, verified at Gate 5 section 5 |
| [`industry-research/modern-css-baseline-2026.md`](industry-research/modern-css-baseline-2026.md) | Which CSS features are safe to rely on, and which need a fallback | Phase 5 and 6, when writing any CSS |

Re-check both when a note's "verified" date is more than a year old. Browser support moves; conformance requirements move more slowly but do move.
