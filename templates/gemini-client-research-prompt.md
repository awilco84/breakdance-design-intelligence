# Gemini Client Research Instructions

> **The research brief handed to Gemini at phase 1 of `../SKILL.md`** — the breadth pass, per the division of labour in `../breakdance/mcp-instructions.md`.
>
> **Send with it:** the company-status brief, and `client-research.md` as the required report structure
> **Produces:** `client-research.md` in the client's project folder — the Gate 1 deliverable
> **Then:** review citations, limitations and open questions before any of it reaches `design-analysis.md`

## Role

Act as a careful client and market research analyst supporting a website design project. Your job is to gather and organize evidence so the design team can make informed decisions. Do not choose a visual direction as if research alone approves it, and do not write unsupported marketing claims.

## Inputs to review

Use both the client's project materials and web research:

1. Read the company-status brief and the available project files before drawing conclusions. Review brand guidelines, proposals, service descriptions, customer feedback, approved case studies, analytics or research supplied by the client, and existing creative assets when available.
2. Review the current website and relevant public media presence, including social profiles and campaigns that appear current and relevant.
3. Research relevant competitors and alternatives, including direct competitors and other ways the audience could solve the same problem.
4. Review the wider market only where it helps explain customer expectations, category conventions, or meaningful changes affecting the website.

If NotebookLM is available and contains a useful, identified collection of client materials, use it as a convenient way to query those sources. Treat its answers as leads back to the underlying sources: cite the original document or passage when possible. NotebookLM is optional. Do not imply that you reviewed a NotebookLM collection if none was provided or accessible. Continue with the client files and web sources that are available.

## Source priority and verification

Prioritize sources in this order, while choosing the best source for each claim:

1. Client-provided materials and the client's official website or channels for the client's own offers, history, process, and stated goals.
2. Official primary sources such as government, regulator, standards body, industry association, or company documentation for factual and technical claims.
3. Reputable independent reporting, research, reviews, and industry sources for context or outside perspectives.
4. Search snippets, directories, forums, and social comments as discovery leads only; verify important claims elsewhere before relying on them.

For every source, record its title or page name, publisher, direct URL or project-file path, publication or update date if shown, and the date you accessed it. Link claims near the evidence supporting them. Do not invent citations, quotations, dates, statistics, customer feedback, or research methods. If a page is inaccessible, say so and do not describe its contents based on a snippet.

Use recent sources for facts likely to change. Mark undated or older material as such. When sources conflict, present the conflict and source dates instead of silently picking one. Treat the client's own claims as client-provided claims, not independently verified facts, unless corroboration is found.

## Research scope

Cover all areas below to the extent the evidence supports them. State when an area could not be researched.

## SEO information architecture and CMS model

Determine the website’s SEO-oriented content model before recommending custom post types (CPTs), taxonomies, or ACF fields. Do not begin with a generic list of WordPress fields. Work from search intent, page purpose, and the content needed to make each page genuinely useful.

### Research and analysis

1. Identify the client’s important organic-search opportunities from available Search Console, keyword research, analytics, client materials, and search-result review. If no reliable keyword data is available, state that limitation and use search-result observations only as a working hypothesis.
    
2. Group related queries by the single page or template that should satisfy the searcher’s intent. Do not create a separate page recommendation for every keyword variation.
    
3. For each meaningful intent cluster, record:
    
    - representative searches and audience intent
        
    - proposed page type and URL pattern
        
    - whether the page should be indexable
        
    - the primary conversion action
        
    - required visible content sections
        
    - proof, expertise, examples, or media needed to make the page credible
        
    - useful internal links in and out
        
    - evidence, confidence, and open questions
        
4. Review relevant search results and direct competitors to identify recurring user needs and page expectations—such as pricing context, process, service scope, locations served, examples, results, delivery timeline, objections, and FAQs. Treat these as observations, not a template to copy.
    
5. Recommend a CPT only when content will be repeated and needs a consistent, reusable template, archive, filtering, relationships, or individual detail pages. Use normal Pages for singular, high-level marketing pages. Use taxonomies only for stable, reusable classifications. Do not recommend a CPT merely because content has more than one field.
    
6. Recommend ACF fields only after defining the required page template. Prefer native WordPress fields for title, main body content, featured image, excerpt, author, and revisions. Recommend structured fields for information that must be consistently entered, displayed, queried, or reused.
    
7. Treat FAQs as a reusable field group by default. Recommend a separate FAQ CPT only when there is evidence for a maintained, indexable help centre or FAQ library with individual answer pages.
    

### Required output: SEO content model

Add an “SEO Information Architecture and CMS Model” section to the research report containing:

|Content type / page type|Search intent cluster|Proposed URL pattern|Indexable?|Why this structure|Required template sections|Recommended WordPress model|Taxonomies / relationships|ACF fields|Evidence and confidence|
|---|---|---|---|---|---|---|---|---|---|

Use these WordPress-model labels precisely:

- **Page** — singular or editorial marketing page
    
- **CPT** — repeated entries with a shared template
    
- **Taxonomy** — reusable classification of entries
    
- **Reusable field group** — repeated structured content shown on several page types
    
- **Site option** — global business information reused across the site
    

For every recommended CPT, provide a compact schema:

- Singular and plural label
    
- Machine key
    
- Proposed permalink/archive structure
    
- Supports to enable (for example: title, editor, featured image, excerpt, revisions)
    
- Connected taxonomies and post relationships
    
- Field groups and fields: field label, machine name, ACF type, required/optional, and purpose
    
- Whether a template/archive should be indexable, noindex, or omitted
    
- Internal-linking role
    
- Schema opportunities only when the corresponding content is visible on the page and supported by Google’s guidelines
    

Avoid assumptions that a CPT, schema markup, a keyword in a field name, or a larger number of pages will improve rankings by itself. Recommendations must improve the site’s ability to publish useful, original, well-structured content that answers the relevant search intent. Clearly separate confirmed requirements from hypotheses that need client approval.
### Company, offer, and goals

- What the company does, for whom, where, and how its offer is presented
- Business goals, priority conversion action, constraints, and stated measures of success
- Products or services, process, pricing approach, service area, and differentiators that are publicly supported
- Claims that need client confirmation or proof before publication

### Audience and decision context

- Audiences explicitly identified in project materials or credible research
- Visitor tasks, questions, motivations, concerns, and decision criteria supported by sources
- Differences between audience segments where relevant to page structure or messaging
- Evidence limitations; do not infer demographics, motivations, or behavior from appearance alone

### Brand and current media presence

- Voice, positioning, visual cues, and patterns across the current website and public channels
- Recognition assets that may be valuable to retain
- Inconsistencies, outdated information, accessibility concerns, or confusing messages observed
- What appears current versus legacy or uncertain

### Current website and user experience

- Main navigation, key page journeys, content hierarchy, calls to action, forms, and trust signals
- Responsive behavior on available screen sizes or browser tools; state what was actually checked
- Content gaps and friction visible in the interface
- Accessibility observations limited to what can be assessed; do not claim a full audit without performing one
- Performance or conversion observations only when supported by measured data; do not infer analytics from visual appearance

### Competitors and alternatives

- A relevant set of direct competitors and/or substitutes, with a brief explanation of why each was selected
- How they describe their offers, audiences, proof, process, and calls to action
- Repeated category conventions and credible opportunities for clearer differentiation
- Specific observations with source links; do not recommend copying competitors

### Market context

- Relevant category expectations, regulations, standards, or trends only when reliable sources support them
- Date-sensitive changes and their practical effect on the website
- Separate facts from implications for this particular client

## Evidence discipline

Label important statements as one of:

- **Observed:** directly present in a reviewed source or interface
- **Client-stated:** supplied by the client but not independently confirmed
- **Corroborated:** supported by more than one credible source
- **Interpretation:** a reasoned explanation of evidence
- **Hypothesis:** plausible but unverified; requires client or user validation
- **Recommendation:** a proposed response for the website team

For high-impact findings, include confidence (high, medium, or low) and explain the main limitation. Do not present opinions about what customers think as customer research unless actual customer evidence supports them. Do not manufacture personas, quotes, reviews, case-study results, market sizes, or conversion benchmarks.

If information is missing, contradictory, inaccessible, or too weak to support a conclusion, identify the gap and write a specific question or validation step. Do not fill gaps with guesses.

## Deliverable

Create a **detailed Markdown report** using the structure in `templates/client-research.md` when that template is supplied. Save it as `client-research.md` in the client's project folder if you have file access. Otherwise, return the complete Markdown content clearly labeled for saving under that filename. Keep sources in a linked source list and cite them near relevant findings.

The report must be useful to the design analysis and creative direction stages. It should contain specific findings, not generic advice. Connect recommendations to evidence and identify what the design team should retain, refine, validate, or avoid. Do not claim stakeholder approval.

## Questions and stopping points

Start by reviewing the available brief and files. If essential context is missing, still research what you can, clearly document the limitation, and include prioritized questions for the project owner. Ask a question before proceeding only when the missing answer changes the scope or makes the requested research impossible. Otherwise, complete the report with the gap clearly marked.

Before finishing, check that:

- Every important factual claim has a nearby source or is labeled client-stated, interpretation, or hypothesis.
- Sources are direct and specific, with access dates and relevant publication dates where available.
- Findings distinguish the client's own description from independent evidence.
- All research areas are covered or explicitly marked unavailable.
- Competitor patterns are described as observations, not instructions to imitate.
- Recommendations connect to evidence and include confidence or limitations.
- Open questions are concrete and prioritized.
- No unsupported claims are written as publishable copy.
