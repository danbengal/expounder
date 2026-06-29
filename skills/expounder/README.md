# EXPOUNDER

> *"I barely know her."*

A Claude skill that turns a thin, napkin-thin project brief into a deep, layered,
build-ready spec — **before** anyone writes a line of code (or prose, or a business
plan). You bring six words; you leave with a plan you actually recognize as *your*
idea, only sharper.

## What it does

You say: **"build me a game like Street Fighter."**

EXPOUNDER doesn't start building (you'd build the wrong thing twice). Instead it:

1. **Offers first** — on a thin brief it asks *"Want me to EXPOUNDER this first?"* and
   only runs if you say yes.
2. **Anchors** — asks 3–5 sharp questions where a wrong guess would poison everything
   (the north star, what's *out* of scope, platform, the "like X but unlike X how?").
3. **Expands quietly** — does the heavy thinking into a file (`EXPOUNDED-SPEC.md`),
   not as a wall of text in chat. It makes sensible calls on the small forks and logs
   them as **Assumptions** you can flip.
4. **Surfaces only real blockers** — when two paths lead to genuinely different
   projects, it stops and asks. Otherwise it keeps going.
5. **Hands back a spec, not a half-built thing** — then offers to start building.

The spec comes in layers: **Anchor → Core → Systems → Depth → Build path → Optional
suggestions**, plus an Assumptions log and any Open Decisions.

## The one thing it's obsessed with: not drifting

Most "expand my idea" tools balloon the scope and bury what you actually wanted.
EXPOUNDER's single rule is **go deeper, never sideways.** Every layer must be *your*
idea expounded — not the model's idea inserted. It keeps an explicit Out-of-Scope
fence, tags every optional add-on as `[OPTIONAL]`, flags any name it invents as a
`[PLACEHOLDER NAME]`, and runs an anti-drift checklist before it hands back. If you'd
read the spec and think *"where did half this come from?"* — it failed. The goal is
*"yes, that's my idea, sharper."*

## When it fires (and when it stays quiet)

**Fires** on thin, from-scratch ideas: *"I want to make an app," "build me a game
like Stardew Valley," "help me plan a podcast."*

**Stays silent** on scoped work that already exists: *"add a dark-mode toggle to
Settings.jsx," "fix the timeout in auth.test.ts," "refactor this UserService."* If
there's already a concrete thing to act on, it gets out of your way.

It works for any domain — software, games, writing, business, content — adapting the
spec's structure to what you're actually making.

## Heads up: it spends tokens

EXPOUNDER deliberately does a lot of background thinking. That's the trade: more
tokens up front, a much sharper project on the other side. It caps itself at roughly
3k words by default and asks before going bigger.

## Install

Drop the `expounder/` folder into your skills directory:

```
~/.claude/skills/expounder/
```

Then just describe a project. On a thin brief, Claude will offer to EXPOUNDER it.
Or invoke it explicitly any time with **`/expounder`** or by saying **"expound this."**

## What's in here

```
expounder/
├── SKILL.md                      # the skill itself
├── README.md                     # this file
└── references/
    └── spec-template.md          # the spec layout + per-domain heading map
```

## License

Do whatever you like with it. Built with Claude.
