# EXPOUNDED-SPEC.md — template & domain mapping

Read this right before writing the spec file. Use the template's bones; rename the
layer headings to fit the domain using the mapping below. A novel isn't a SaaS app —
the *structure* (anchor → core → parts → detail → path → optional) is universal, but
the *words* should match what the user is actually making.

## Domain heading map

| Layer | Software / app | Game | Writing (novel, script) | Business / content |
|------|----------------|------|--------------------------|--------------------|
| 0 Anchor | Anchor | Anchor | Premise & promise | Thesis / value prop |
| 1 Core | Core product | Core loop | Core story & voice | Core offering |
| 2 Systems/structure | Architecture & components | Systems & mechanics | Plot, POV, structure | Operations & model |
| 3 Depth & detail | Data, states, edge cases | Numbers, movesets, states | Characters, arcs, scenes | Pricing, segments, funnel |
| 4 Build path | Build milestones (MVP) | Build milestones (slice) | Drafting plan (sample + synopsis) | Launch plan (pilot) |
| 5 Suggestions | Optional features | Optional content | Optional threads | Optional growth bets |

If the domain isn't in this table, keep the universal intent of each layer and name
the headings in the user's own vocabulary.

## File template

Adapt the headings per the map; keep the four bottom sections (Build path through
Open Decisions) as-is — they're domain-agnostic.

```markdown
# [Project Name] — Expounded Spec
<!-- if the name is yours-invented, write it as [PLACEHOLDER NAME: ...] -->

## Anchor
- **North star:** the one thing this must nail, in 2–3 sentences.
- **Non-negotiables:** the hard constraints and must-haves.
- **Out of scope:** what's deliberately excluded (the anti-drift fence).

## Core
What it is, who it's for, the essential experience. The irreducible version.

## Systems / Structure
The major parts and how they connect. The skeleton.

## Depth & Detail
Per-part specifics: states, flows, concrete numbers, edge cases.

## Build / Production Path
Sequenced milestones, dependencies, risks, and the smallest first version worth shipping.

## Suggestions (Optional)
- [OPTIONAL] ... — *ties to north star via ...*

## Assumptions
- Assumed ... because ... — flip if wrong.
- [PLACEHOLDER NAME: ...] — invented; rename freely.

## Open Decisions
- [ ] ... (needs you: option A vs option B, because they lead to different projects)

## Build Handoff
**Kickoff prompt** (paste into a fresh build session to start):
> Build the project specced in `EXPOUNDED-SPEC.md`. North star: <one line>. Start with
> <smallest first milestone from the Build Path>. Honor the Anchor and Out-of-Scope —
> don't re-decide them. Ask me only the Open Decisions if they're still unresolved.

**First tasks:**
1. ...
2. ...
3. ...
```

The Build Handoff is what turns the spec from a document into momentum — write the
kickoff prompt so a builder can run it verbatim, and keep the first tasks concrete
enough to start in the next five minutes.

## Reminders while writing

- Every section must serve the north star. If it doesn't, cut it or tag it `[OPTIONAL]`.
- Make sensible calls; log them under Assumptions. Don't stack up questions.
- Flag every invented name as a `[PLACEHOLDER NAME: ...]` assumption.
- Default ceiling ~3k words / Layers 0–4. Bigger only if the user okays it.
