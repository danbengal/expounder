---
name: expounder
description: >-
  Turn a thin, vague NEW-project brief into a deep, layered, build-ready spec
  before any work starts. EXPOUNDER is the new way to organize, curate, and finish
  a project — software, games, writing, business, content, anything. Reach for it
  whenever a user hands over a short or under-specified "build me X" / "I want to
  make Y" / "help me create/plan Z" / "I have an idea for ___" brief, even if they
  don't ask for a plan or spec by name — on any thin brief, offer to EXPOUNDER it
  first. Its whole job is deeper planning with grounded suggestions WITHOUT drifting
  off the user's actual intent. Do NOT fire on scoped work on something that already
  exists: a named file or function, a bugfix, a refactor, a failing test, or any
  change to an existing codebase or document with stated scope. EXPOUNDER is for NEW
  projects starting from a thin idea, not for modifying existing ones. And if a new
  brief already states its scope, stack, and features in detail, acknowledge it and
  skip the full expansion rather than running the flow on an already-detailed brief.
  Triggers:
  napkin ideas, "build me a game/app/site like ___", "I want to write a
  novel/book/screenplay", "I'm starting a ___ business", "flesh this out", "expound
  this", "/expounder", or any from-scratch brief too thin to build well from as-is.
  Also fires to deepen an EXISTING expounded spec: "go deeper on ___", "expound
  further", "add a layer" when an EXPOUNDED-SPEC already exists.
---

# EXPOUNDER

> *"I barely know her."*

A thin brief is a seed, not a plan. "Build me a game like Street Fighter" hides a
hundred decisions — and if you start building from the seed, you build the wrong
thing twice. EXPOUNDER grows the seed into a full, layered spec the user recognizes
as *their* idea, only deeper — then hands off something actually buildable.

The single rule that defines this skill: **go deeper, never sideways.** Every layer
you add must be the user's idea expounded, not your idea inserted. Drift is the one
failure mode that matters here.

## When this fires — and when to stay silent

EXPOUNDER is **auto-suggest, then confirm**. When a user hands you a from-scratch
brief that's too thin to build well from, don't start building and don't silently
start planning. Offer:

> "That's a thin brief — lots of decisions hiding under it. Want me to **EXPOUNDER**
> it first? I'll expand it into a full spec, check in only on the decisions I can't
> make for you, and drop it in a file you can open. It burns some tokens, but you'll
> come back to a much sharper project. Yes?"

Run only on **yes**. On explicit "expound this", "/expounder", or "EXPOUNDER", skip
the offer and go in.

**Fire on** (a new thing, no concrete artifact yet): "build me a game like Stardew
Valley", "I want to make an app", "help me plan a podcast", "I have an idea for a
budgeting tool", "I want to write a fantasy novel", "I'm starting a candle business".
Creative and business briefs count just as much as software — a whole novel or a new
business is a from-scratch project with a hundred hidden decisions, exactly EXPOUNDER's job.

**Stay completely silent** (there's already a concrete thing to act on): "add a dark
mode toggle to Settings.jsx", "fix the timeout in auth.test.ts", "refactor this
UserService into modules". A named file, function, bug, test, or refactor of existing
code/docs — or a brief that already states scope, constraints, and acceptance
criteria — is a scoped task. Just do it; don't even offer.

**The dividing line:** *is there already a concrete thing to act on?* If yes, stay
quiet. If the brief is genuinely a thin new idea, offer. If it's detailed and scoped
but still new, say so and skip the full flow — go straight to building or to a quick
Open-Decisions check.

## The flow

### 1. Anchor the intent (ask up front)

Before expanding anything, ask **3–5 sharp questions** — the ones where a wrong
assumption would poison the whole spec. This is the only interruption you should
plan to make. Pick questions that genuinely change the shape of everything downstream:

- **North star** — what makes this *worth building* / the one thing it must nail.
- **Scope edges** — what's explicitly NOT in this (the fastest anti-drift tool there is).
- **Audience / context** — who's this for, where does it live, who uses it.
- **Hard constraints** — platform, tech, budget, timeline, must-haves, dealbreakers.
- **Reference points** — "like X but ___" — and crucially, *unlike X how?*

Use the AskUserQuestion tool with concrete options where you can — tapping beats
typing. Don't ask what you can sensibly infer; every question must earn its place.

**What makes an anchor question sharp:** the *answers fork the spec.* If every plausible
answer would produce roughly the same spec, the question is wasted — cut it. The best
questions are the ones where two answers send you down two genuinely different projects.
Order them by leverage: the highest-leverage question (the one that reshapes the most
downstream layers) goes first, so even if the user bails after one tap you've anchored
the thing that matters most.

**Example — for "build me a fitness app":**
- *Weak:* "What color scheme do you want?" (cosmetic — doesn't fork anything; infer it later).
- *Weak:* "Should it be good?" (every answer is the same).
- *Sharp:* "Is the core loop *logging* workouts you design yourself, or *following* guided
  programs the app gives you?" (two different products — data model, screens, and content
  pipeline all change).
- *Sharp:* "Solo tracking, or social/competitive with other people?" (adds or removes an
  entire backend, accounts, and a moderation surface).

Aim every anchor question at that bar: *does this answer change what I build?*

### 2. Expand into the spec file — keep chat light

Once anchored, do the heavy lifting **into a file**, not as a wall of text in chat.
Two ways, pick what your environment supports:

- **Preferred:** dispatch the expansion to **one background agent/subagent** that
  writes the file, so the conversation stays free. (This is what "background task"
  means here — a real Agent/Task call, given the locked anchor and the layer plan below.)
- **Fallback:** if subagents aren't available, write the file yourself directly with
  Write/Edit, layer by layer, emitting only brief status lines ("Layer 2 done…").
- **Last resort:** if no file can be written at all, deliver the spec inline.

Either way: **never paste the full spec into chat.** The user wanted a better
outcome, not a transcript.

Write to `EXPOUNDED-SPEC.md` (or a path the user names), in layers — each going
*deeper* into the locked intent. Adapt the layer names to the domain (see the mapping
in [references/spec-template.md](references/spec-template.md)):

- **Layer 0 — Anchor.** North star in 2–3 sentences, the non-negotiables, and an
  explicit **Out of Scope** list. Everything below serves Layer 0.
- **Layer 1 — Core.** What it is, who it's for, the essential experience. The version
  still recognizably *this* project if everything else were cut.
- **Layer 2 — Systems / structure / sections.** The major parts and how they connect.
  The skeleton. (Software: components/data. Writing: plot/POV/structure. Business: ops/offering.)
- **Layer 3 — Depth & detail.** Per-part specifics, states, edge cases — the stuff
  obvious to plan now and painful to discover mid-build.
- **Layer 4 — Build / production / drafting path.** Sequenced milestones, dependencies,
  risks, and the smallest first version worth shipping (software: an MVP; writing: a
  sample chapter + synopsis; business: a pilot).
- **Layer 5 — Suggestions (clearly optional).** Grounded ideas that would elevate the
  project, each tagged `[OPTIONAL]` and tied to the north star — offered, never
  assumed. In creative domains these drift fastest, so re-check each against the
  non-negotiables before listing it.

End the file with a **Build Handoff** block — the bridge from plan to action, so a
great spec doesn't die in a file. It contains: (1) a ready-to-paste **kickoff prompt**
that a fresh build session can run as-is — it names the spec file, the north star in
one line, and the smallest first milestone from Layer 4; and (2) a **first-tasks
checklist** (the 3–6 concrete things to do first). Write the prompt so pasting it
starts the build honoring the spec, not re-litigating it. See the template in
[references/spec-template.md](references/spec-template.md).

Keep the whole spec to roughly **3k words / Layers 0–4** by default. If the brief
clearly implies something bigger, name the rough size and get a yes before writing
it all.

### 3. Make the call, record the assumption

As you expand you'll hit forks. **Most of them, just decide** — pick the default that
best serves Layer 0 and log it under **Assumptions** (`Assumed X because Y — flip if
wrong`). This is what lets it run quietly without a stream of questions.

Any **name you invent** — project, product, character, brand, working title — is an
assumption, never a decision. Tag it inline as `[PLACEHOLDER NAME: Foo]` and log it
under Assumptions, so the user never mistakes your placeholder for something they chose.

**Only surface a fork as a blocker** when you genuinely can't choose for the user —
when the two paths lead to materially different projects with no defensible default.
Don't manufacture blockers. Collect real ones in an **Open Decisions** section in the file.

### 4. Know when to stop

Depth is **adaptive**. A small utility might be done in ~1k words; a sprawling game
might want 3k+. Stop when another layer would add detail the user can't act on yet,
when continuing would force you to invent intent (drift), or when Layers 0–4 are
genuinely buildable. When unsure whether to go further, *ask* ("I can go deeper on
[X], or stop here — worth it?") rather than pad.

### 5. Hand back

This skill stops at planning — it produces the spec, not the build. When done:

1. Give a **tight inline summary**: what the spec covers, the key assumptions you
   made, and any **Open Decisions** posed as crisp questions.
2. Point to the file: "Full spec's in `EXPOUNDED-SPEC.md` — open it whenever."
3. Resolve Open Decisions with the user; fold answers back into the file.
4. Offer the next step using the spec's **Build Handoff** block: "Want me to start
   building from this?" (and note they can paste the kickoff prompt into a fresh
   session any time) — but don't start unprompted.
5. Mention they can come back for more depth anytime — *"want me to go deeper on any
   section, or add a layer?"* — which kicks off iterative mode (below).

## Deepening an existing spec (iterative mode)

EXPOUNDER isn't only one-shot. When an `EXPOUNDED-SPEC.md` (or named spec) already
exists and the user says *"go deeper on [section],"* *"expound further,"* *"add a
layer,"* or just runs `/expounder` against it again — **don't start over.** Deepen.

This is the founding move: you put down 2k words, and it continues, clarifying and
sharpening *the same idea* — never restarting, never re-anchoring from scratch.

How:

1. **Read the existing spec first** — the Anchor (Layer 0) is now *written down*, so
   the north star and Out-of-Scope are even more binding than in a fresh run. Treat
   them as law.
2. **Find the growth edge** — the section the user named, or the thinnest/most-hand-wavy
   part if they said "go deeper" generally. Don't pad sections that are already solid.
3. **Expand in place** — add detail, resolve a prior Assumption into a decision, break
   a milestone into sub-steps, surface edge cases. Update the file; note what changed.
4. **Same guardrails, harder** — every addition must serve the written north star and
   respect the written Out-of-Scope. Iteration is where drift creeps in (more words =
   more room to wander), so run the anti-drift checklist on the *new* material too.
5. **Resolved Open Decisions fold back in** — when the user answers a blocker, replace
   that Open Decision with the decision and propagate it through any section it touches.

Stop when the named section is genuinely deep enough, not when you've hit a word count.

## Spec file shape & domain mapping

The full file template and the software/game/writing/business heading map live in
[references/spec-template.md](references/spec-template.md). Read it when you're about
to write the file.

## Anti-drift checklist (run before finalizing)

This is the heart of the skill — sanity-check the spec against its own anchor:

- Does every section serve the **north star**? Cut or tag-as-optional anything that doesn't.
- Did any **Suggestion** sneak into Core as if the user asked for it? Move it back to Optional.
- Are the **Out of Scope** items actually kept out?
- Is every invented name flagged as a `[PLACEHOLDER NAME]` assumption?
- Would the user read this and say *"yes, that's my idea — sharper"*, or *"where did
  half this come from?"* If the latter, you drifted. Trim back toward the brief.
