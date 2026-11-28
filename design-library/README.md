# Design Library

> **Referenced at phase 5 of [`../SKILL.md`](../SKILL.md)** — Gate 4, Design system.
>
> **Architecture rules:** [`../breakdance/global-styles.md`](../breakdance/global-styles.md) — token model and class layers
> **Promotion rule:** [`../breakdance/component-standards.md`](../breakdance/component-standards.md)
> **Promotion decisions are recorded in:** section 7 of [`../templates/design-system-spec.md`](../templates/design-system-spec.md), reviewed at Gate 5 in section 3 of [`../templates/design-review.md`](../templates/design-review.md)

## This folder is empty, and that is correct

It holds nothing yet because nothing has earned a place in it.

A pattern reaches this folder by being built for a real client, against real research, and then proving itself in a second realistic context. That is the promotion rule in `../breakdance/component-standards.md`: *"Do not make a component global until it has a stable purpose and has been used or reviewed in more than one realistic context."* Until a pattern has that history, it is a guess with good formatting.

## Why it is not pre-filled

Three rules in this skill each independently rule out shipping a starter kit here.

| Rule | Source | What it rules out |
| --- | --- | --- |
| A site must feel native to the company, not like a generic agency template | `../SKILL.md` "Purpose" | A stock catalogue of heroes, cards, and testimonial blocks |
| Nothing becomes global before a second real use | `../breakdance/component-standards.md` | Promoting anything from a single project |
| Evidence before assumptions; aesthetic preference alone is not strategy | `../core/design-philosophy.md` | Pre-set values — a spacing scale, a type ramp, grid breakpoints — chosen before any research exists to justify them |

The third is the one that is easiest to talk yourself past. Token *roles* are architecture and belong in `../breakdance/global-styles.md` "Token model", which already defines them. Token *values* — the actual scale steps, clamp ranges, line-heights, radii, and grid floors — are design decisions. A ramp carried in from a previous project is that project's answer, not this client's, and it arrives with none of the reasoning that produced it.

So the roles are documented once, in the architecture. The values are decided per client at Gate 4 and recorded with a reason in section 3 of `../templates/design-system-spec.md`.

## Where a client's system actually lives

In the client's own Breakdance site, and in that client's `design-system-spec.md`. Not here.

Follow `../breakdance/global-styles.md` "Build order" to establish it, and read `../breakdance/platform-constraints.md` first — it covers what to do before importing anything, and why certain rules are shaped the way they are.

## What has to be true before anything is added here

Anything added must state, in the file itself:

- **Purpose** — the problem it solves, and when it should be used
- **Why it works** — the reasoning or evidence behind it, not a restatement of the CSS
- **Why it is kept** — what degrades without it
- **Where it has been used** — the two or more real contexts that earned its promotion
- **Scope** — the token roles it requires and the classes it assumes

That is `../breakdance/component-standards.md` "Component anatomy" applied to anything shared between projects. An addition that is only convenient is not justified, and an addition with one context behind it is not ready.

The category subfolders exist to receive patterns that eventually qualify. Leaving them empty is the honest state until one does.
