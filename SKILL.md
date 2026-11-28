---
name: breakdance-design-intelligence
description: Build an evidence-led, brand-specific design system and Breakdance website direction from a company's current status, media presence, and client project materials.
---

# Breakdance Design Intelligence

## Purpose

Turn a company’s real current state into a usable, branded website design system. The result should feel native to the company’s position and audience—not like a generic agency template.

## Start with the company brief

Before proposing a visual direction, locate and read the company-status Markdown file in that company’s project folder. Treat it as the working source of truth. It should ideally cover:

- Business, offer, audience, and geography
- Current goals, constraints, and priority conversion action
- Existing website, social profiles, campaigns, photography, video, and brand assets
- What is working, what feels outdated, and what must remain recognizable
- Competitors, differentiation, proof, and customer objections
- Any voice, accessibility, compliance, timeline, or stakeholder constraints

If important information is missing, state the gap and make only clearly labeled working assumptions. Do not invent the company’s current position, visual assets, customer perception, or results.

## Evidence-led direction

Use the company’s current media presence as evidence, not as a style cage. Identify what should be retained, refined, or deliberately changed. Separate observed facts from interpretation and recommendation.

Design direction should connect these five things:

1. The company’s business goal
2. The audience’s motivation and hesitation
3. The brand’s credible personality and visual equity
4. The content and proof already available
5. The website behavior needed to earn the next action

## Client research workflow

Use `client-workflow/research-process.md` to run the research phase. Gemini is the primary research analyst for web and client-provided materials. Give it `templates/gemini-client-research-prompt.md` and the client-status brief; have it create a detailed `client-research.md` using `templates/client-research.md`. NotebookLM is an optional source-grounded aid when a useful client collection is available. Review the resulting citations, limitations, and open questions before using findings in design analysis. Do not treat Gemini's recommendations as client-approved decisions.
## Cross-model review loop

When Gemini and Claude are available to the workflow, use them as independent reviewers rather than as sources of interchangeable copy:

1. Give both the same concise company brief and a clearly scoped question.
2. Ask Gemini to identify patterns in the current presence, audience signals, and market positioning.
3. Ask Claude to challenge the emerging direction for clarity, distinctiveness, conversion logic, accessibility, and implementation risk.
4. Compare their points against the company brief and actual evidence. Resolve disagreements with reasoning; do not use a vote.
5. Feed the strongest, evidence-supported critique into one revised design direction.

Record which ideas were adopted, rejected, or deferred and why. Never represent an internal draft as Gemini or Claude feedback. If either model is unavailable, continue with a structured internal critique and label it accurately.

## Deliverables

For each company, produce or update:

- A short current-state summary: strengths, gaps, opportunities, and risks
- A creative direction: positioning, tone, design principles, and visual territory
- A brand-specific design system: color roles, typography roles, spacing, imagery, UI patterns, motion, and accessibility choices
- A Breakdance implementation map: Global Settings, variables, selector collections, component classes, Global Blocks, and library parts
- A page and conversion direction grounded in the company’s real offer and proof

## Breakdance implementation rules

Follow the standards in `breakdance/` and the principles in `core/`.

- Prefer native Breakdance elements and shared Global Settings.
- Use a class-based design system through selectors for repeatable layout and components.
- Use Global Blocks for structures that must remain synchronized; use Design Library parts for independently editable starting patterns.
- Use custom CSS or code only for a documented platform limitation or required advanced behavior.
- Keep every client’s tokens and components brand-specific, even when the underlying class architecture is shared.

## Quality bar

The final system must make it easy to build a coherent website without copying local styles from section to section. It should make a visitor understand the business, trust its claims, and know the next action—on any screen size.

