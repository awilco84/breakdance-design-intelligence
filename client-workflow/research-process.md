# Research Process

> **Phase 1 of [`../SKILL.md`](../SKILL.md)** - ends at **Gate 1, Current state** ([`approval-process.md`](approval-process.md)).
>
> **Inputs:** the company-status brief in the client project folder
> **Use:** [`../templates/gemini-client-research-prompt.md`](../templates/gemini-client-research-prompt.md) to brief the research pass; [`../templates/client-research.md`](../templates/client-research.md) as the report structure
> **Produces:** `client-research.md` in the client project folder
> **Next:** [`brand-analysis.md`](brand-analysis.md) (phase 2), then [`design-analysis.md`](design-analysis.md) (phase 3)

## Goal

Gather reliable, relevant evidence that helps the design team understand the client, its visitors, and the website's job. The research handoff should make it clear what is known, what is inferred, and what needs validation.

## Workflow

1. **Read the client brief and project files.** Record the business goal, offer, audience, geography, conversion action, known proof, assets, and constraints. List missing context before research.
2. **Prepare the Gemini handoff.** Use `../templates/gemini-client-research-prompt.md`. Include the company-status brief and accessible project materials. Give the prompt the client project folder path and report destination when Gemini has file access.
3. **Research across the full scope.** Cover the company and offer, audience and decision context, brand and public media, current website and user experience, competitors and alternatives, and relevant market context. Review client/web sources. NotebookLM may be used when a useful source collection is available; it is optional and its underlying sources should be cited.
4. **Prioritize and verify sources.** Prefer client materials and official sources for the client's own facts and authoritative claims. Use reputable independent sources for context. Track direct links or file paths, source dates, access dates, and limitations. Verify important claims and disclose conflicts.
5. **Separate evidence types.** Keep observations, client-stated claims, corroborated facts, interpretations, hypotheses, and recommendations distinct. Mark confidence and avoid inventing audience insights or results.
6. **Produce the report.** Use `../templates/client-research.md` as the detailed Markdown report structure. Save as `client-research.md` in the client project when file access permits; otherwise return complete Markdown content for saving there.
7. **Review before handoff.** Check citations, dates, unsupported claims, gaps, and whether recommendations follow from evidence. The report informs design analysis; it does not approve a creative direction or replace client validation.

## Research handoff

Pass the completed `client-research.md` and source materials forward. Carry the highest-priority findings, source links, confidence, limitations, open questions, and recommendations.

`brand-analysis.md` comes next (phase 2, Gate 2): it decides what in the current brand is retained, refined, or replaced. `design-analysis.md` then synthesises research and the approved brand platform into design requirements and a decision log (phase 3). Research informs both; it approves neither.
