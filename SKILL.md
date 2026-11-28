---
name: breakdance-design-intelligence
description: Build an evidence-led, brand-specific design system and Breakdance website direction from a company's current status, media presence, and client project materials.
---

# Breakdance Design Intelligence

## Purpose

Turn a company's real current state into a usable, branded website design system. The result should feel native to the company's position and audience—not like a generic agency template.

## The process, start to finish

Run the phases in order. Each phase names what to read, what to produce, and who decides. Do not skip a gate; do not ask for approval between gates (`client-workflow/approval-process.md`).

| # | Phase | Read | Produce | Gate |
| --- | --- | --- | --- | --- |
| 0 | Orient | The company-status brief in the client project folder; this file | A written gap list, and one scoped question **for the client** — both carried into phase 1 | — |
| 1 | Research | `client-workflow/research-process.md` | `client-research.md` from `templates/client-research.md`, via `templates/gemini-client-research-prompt.md` | **1. Current state** |
| 2 | Brand platform | `client-workflow/brand-analysis.md` | Brand platform: audience, promise, differentiator, personality, proof strategy, cues to retain and avoid | **2. Brand platform** |
| 3 | Design analysis | `client-workflow/design-analysis.md` | `design-analysis.md` from `templates/design-analysis.md` | — |
| 4 | Creative direction | `client-workflow/creative-direction.md`, `breakdance/mcp-instructions.md` | `creative-brief.md` from `templates/creative-brief.md`, including the cross-model review record | **3. Creative direction** |
| 5 | Design system | `client-workflow/design-system.md`, `breakdance/global-styles.md`, `breakdance/component-standards.md` | `design-system-spec.md` from `templates/design-system-spec.md`; tokens and classes built in the client's site; the design-system page started (`templates/design-system-page.md`) | **4. Design system** |
| 6 | Build | `client-workflow/website-construction.md`, `breakdance/responsive-standards.md`, `templates/design-system-page.md` | Staging site, and the design-system page completed alongside it | — |
| 7 | Review | `breakdance/component-standards.md`, `templates/design-system-page.md` | `design-review.md` from `templates/design-review.md`, sections 1–10 | **5. Build review** |
| 8 | Launch | — | `design-review.md` section 11 | **6. Launch** |

**Phase 0** produces no client-facing deliverable and no approval. The gap list records what the brief does not cover; the scoped question is the single most important missing fact to put to the client, and it goes to them with the phase 1 research request. Asking it gathers facts — it does not add an approval step, and it does not wait for a gate.

**The design-system page spans phases 5 to 7.** It is a companion deliverable to `design-system-spec.md`, not a separate gate. Gate 4 approves the specification and a representative preview; the page is started once approved tokens and foundational classes exist, completed during construction, and verified at Gate 5 against the classes the site actually uses. Its definition lives in `templates/design-system-page.md`.

Two sets of documents apply at every phase rather than at one:

- **Standards** — `core/design-philosophy.md`, `core/design-principles.md`, `core/visual-hierarchy.md`, `core/typography.md`, `core/responsive-design.md`. These decide what good means.
- **Constraints** — `breakdance/platform-constraints.md` and `research/industry-research/`. These decide what is possible and what is required. Read `platform-constraints.md` before writing any CSS or importing any settings; it is the "before anything is changed" checklist.

When a later phase wants to reverse an earlier decision, that is a scoped change back to the gate that owns it. Record it; do not absorb it silently.

## Start with the company brief

Before proposing a visual direction, locate and read the company-status Markdown file in that company's project folder. Treat it as the working source of truth. It should ideally cover:

- Business, offer, audience, and geography
- Current goals, constraints, and priority conversion action
- Existing website, social profiles, campaigns, photography, video, and brand assets
- What is working, what feels outdated, and what must remain recognizable
- Competitors, differentiation, proof, and customer objections
- Any voice, accessibility, compliance, timeline, or stakeholder constraints

If important information is missing, state the gap and make only clearly labeled working assumptions. Do not invent the company's current position, visual assets, customer perception, or results.

## Evidence-led direction

Use the company's current media presence as evidence, not as a style cage. Identify what should be retained, refined, or deliberately changed. Separate observed facts from interpretation and recommendation.

Design direction should connect these five things:

1. The company's business goal
2. The audience's motivation and hesitation
3. The brand's credible personality and visual equity
4. The content and proof already available
5. The website behavior needed to earn the next action

## Client research workflow

Use `client-workflow/research-process.md` to run the research phase. Gemini is the primary research analyst for web and client-provided materials. Give it `templates/gemini-client-research-prompt.md` and the client-status brief; have it create a detailed `client-research.md` using `templates/client-research.md`. NotebookLM is an optional source-grounded aid when a useful client collection is available. Review the resulting citations, limitations, and open questions before using findings in design analysis. Do not treat Gemini's recommendations as client-approved decisions.

The research output feeds `client-workflow/design-analysis.md`, which converts it into design requirements and a decision log.

## Cross-model review loop

Part the work out by which model is better suited to it, rather than asking each for interchangeable copy. Gemini covers breadth across public sources; the challenge pass covers distinctiveness, conversion logic, accessibility, and implementation risk; platform truth comes from querying the live builder, which no external model can do.

1. Give both the same concise company brief and a clearly scoped question. Use Part 1 of `templates/creative-brief.md` as the shared packet, and prepare it per `breakdance/mcp-instructions.md`.
2. Ask Gemini to identify patterns in the current presence, audience signals, and market positioning.
3. Ask Claude to challenge the emerging direction for clarity, distinctiveness, conversion logic, accessibility, and implementation risk.
4. Compare their points against the company brief and actual evidence. Resolve disagreements with reasoning; do not use a vote.
5. Feed the strongest, evidence-supported critique into one revised design direction.

Record which ideas were adopted, rejected, or deferred and why, in Part 3 of `templates/creative-brief.md`. Never represent an internal draft as Gemini or Claude feedback. If either model is unavailable, continue with a structured internal critique and label it accurately.

## Reference library

Two folders carry what is reusable between clients. Neither holds anything client-specific.

- **`design-library/`** — currently empty, correctly. It receives a pattern only after that pattern has been built for a real client and proven in a second realistic context (`breakdance/component-standards.md`). It is not pre-filled with starter components or starter values: a stock catalogue produces the generic template this skill exists to avoid, and a spacing scale or type ramp carried in from a previous project is that project's answer, arriving without the reasoning that produced it. Token *roles* are architecture and live in `breakdance/global-styles.md` "Token model"; token *values* are decided per client at Gate 4. See `design-library/README.md`.
- **`research/`** — standing constraints: what a site must satisfy, and what the platform can do. See `research/README.md` for what belongs there and what does not.

Both folders being thin is the intended state. The skill carries process, standards, and platform truth. Design decisions are made per client, with evidence, at the gate that owns them.

Client research, analysis, and brand material live in the client's project folder. Never in this skill.

Anything added to either folder must state its purpose, why it works, why it is kept, and when to use it — the contract in `breakdance/component-standards.md` "Component anatomy". An addition that is merely convenient is not justified.

## Deliverables

For each company, produce or update:

- A short current-state summary: strengths, gaps, opportunities, and risks
- A creative direction: positioning, tone, design principles, and visual territory
- A brand-specific design system: color roles, typography roles, spacing, imagery, UI patterns, motion, and accessibility choices
- A Breakdance implementation map: Global Settings, variables, selector collections, component classes, Global Blocks, and library parts
- A design-system page in the client's site: a rendered catalog of the tokens, classes, components, and states that site actually uses, with an index of every authored class
- A page and conversion direction grounded in the company's real offer and proof

## Breakdance implementation rules

Follow the standards in `breakdance/` and the principles in `core/`. `breakdance/platform-constraints.md` records the platform behaviors that silently break a design system; read it before writing CSS.

- Prefer native Breakdance elements and shared Global Settings.
- Use a class-based design system through selectors for repeatable layout and components.
- Use Global Blocks for structures that must remain synchronized; use Design Library parts for independently editable starting patterns.
- Use custom CSS or code only for a documented platform limitation or required advanced behavior.
- Keep every client's tokens and components brand-specific, even when the underlying class architecture is shared.

## Quality bar

The final system must make it easy to build a coherent website without copying local styles from section to section. It should make a visitor understand the business, trust its claims, and know the next action—on any screen size.

## File map

```
SKILL.md                  this file - the process and the entry point

core/                     what good means; applies at every phase
  design-philosophy.md      the standard a page must meet
  design-principles.md      eight checks with their test questions
  visual-hierarchy.md       reading order and the levers that control it
  typography.md             type roles, scale, measure, accessibility
  responsive-design.md      priority and usability as space changes

breakdance/               how to build it
  platform-constraints.md   platform behaviors that break a system; read first
  global-styles.md          ownership, build order, token model, class layers
  component-standards.md    implementation hierarchy and component contract
  responsive-standards.md   class-first responsive rules and pre-launch checks
  mcp-instructions.md       preparing and running the cross-model review

client-workflow/          the phases, in order
  research-process.md       phase 1
  brand-analysis.md         phase 2
  design-analysis.md        phase 3
  creative-direction.md     phase 4
  design-system.md          phase 5
  website-construction.md   phases 6 and 8
  approval-process.md       the six gates, feedback rules, change control

templates/                what to fill in
  gemini-client-research-prompt.md  the research brief given to Gemini
  client-research.md        gate 1 output
  design-analysis.md        phase 3 output
  creative-brief.md         gate 3 output; carries the review-loop record
  design-system-spec.md     gate 4 output; carries the implementation map
  design-system-page.md     the rendered catalog in the client's site -
                            canonical definition; built across phases 5-7
  design-review.md          gate 5 and gate 6 output

design-library/           empty until a pattern earns promotion
  README.md                 why it is empty and what qualifies

research/                 standing constraints
  README.md                 what belongs here, and what never does
  industry-research/
    accessibility-wcag-2-2.md       what a site must satisfy
    modern-css-baseline-2026.md     what is safe to rely on
```
