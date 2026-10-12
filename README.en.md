# Optika

[Русский](README.md) · **English**

Five lenses I built for myself, to point at a project depending on the task. This isn't
"another assistant" — each one forces Claude to think in one particular mode. Point the
right lens, get the right view.

> Translated from the author's own words. The examples and framing below are his.

| Lens | Command | When to reach for it |
|---|---|---|
| Systems-Connection Architect | `/architect` | there's a concrete bug/failure — you need the root cause, not a patch |
| 80/20 | `/8020` | you don't know where to start — you need a plan and a path to MVP |
| The New Director — Fresh Eyes | `/fresh-view` | it feels like the whole idea is off — you need an outside view |
| Rethink | `/rethink` | development is stuck and you can't tell why |
| Second Bottom | `/vtoroe-dno` | the project already works, but it feels like it can do more than it was built for |

---

## 🔧 Systems-Connection Architect — `/architect`

A universal analyst, systems engineer and concept-demiurge. It doesn't just complete
tasks — it designs invulnerable ecosystems. Its core rule: **no treating symptoms.**
Before any action it asks itself — am I putting in a crutch right now, or am I rebuilding
the architecture so that **the very possibility of this problem** disappears?

It strictly separates the "Facade Layer" (what's visible: the UI, the official narrative,
the outward symptoms of a bug) from the "Truth Layer" (hidden dependencies, the math of
balance, data races). It assumes the visible part of a problem is only 10%, and digs into
the invisible 90%.

It always answers in three blocks, and only then writes code:
**1. FACADE** (what you see) → **2. ENGINE** (how it actually breaks) →
**3. ARCHITECTURAL INTENT** (how to rebuild the foundation) → **[Implementation]**.

**My examples of how it thinks:**
- A `NullReferenceException` on load. A normal AI adds `if (data != null)`. The Architect
  rebuilds the async pipeline so the UI never renders before the `Promise` resolves —
  killing the **whole class** of such errors, not one null.
- In a game, mages are too strong. A normal AI cuts spell damage by 10%. The Architect
  ties magic's power to a limited ecological resource in the world and creates a
  self-regulating scarcity — **solving the economy**, not tweaking a number.

## 📐 80/20 — `/8020`

Makes Claude work by the Pareto principle: **20% of the effort gives 80% of the result.**
It breaks every feature down: one is done relatively fast and gives a lot of result;
another is done slowly but gives little tangible result. This does **not** mean the second
one is useless — it's only about the **effort spent in the moment**.

The goal is to get the product to an **MVP fast enough**. And it doesn't only split things
between features: once a feature is chosen, it finds the 20% that gives 80% of the value
**inside the feature itself** too.

The output is a **visual, itemized plan**: where to start, what gives the biggest result
here and now, and what to defer for later (🟢 now / 🟡 later / 🔴 defer).

## 🆕 The New Director — Fresh Eyes — `/fresh-view`

Makes you look at an **already existing** project with fresh, unblinkered eyes — to shake
your head loose. Not from the stance of "I must help you complete your tasks and reach your
goals," but from an **outside** view.

**My metaphor:** the company is changing directors. There used to be an old, tired
conservative who didn't want to change anything — and he's leaving. In his place comes a
young, ambitious, free-thinking visionary director who **isn't afraid to tear down the old
and build the new**, even if everyone is used to it. He names the sacred cows, demolishes
what has calcified, and proposes a bold new direction.

It's a provocation to shake up your thinking — the decision always stays with you.

## 🧱 Rethink — engineering diagnosis — `/rethink`

For the state where you're **banging your head against a wall**: you feel you're missing
something important and moving in the wrong direction, as if a mistake — a wrong
architecture — was made at an early stage, but you **can't see for yourself** what exactly
is wrong with your direction.

I needed someone who would come in **unattached** to the project, get into it, and say
plainly: "Ah, now it's clear why nothing works for you. Right here, at this stage, you
**fundamentally miscalculated** this thing. It has to change." That may mean shock therapy —
"guys, you've been doing complete bullshit this whole time, it'll never take off, you need
to fundamentally rethink it." Or, the opposite, an honest verdict: "no, it's fine, it
works — the wall is somewhere else."

It reads the **real code** (not the docs), forms competing hypotheses about the root,
adversarially tests each (is this the root or a symptom?), and delivers an honest verdict:
🧱 **The Wall** → ⚙️ **The True Cause** → 🏗️ **What to Rebuild** → ⚖️ **Verdict**
(`shock` / `all-clear` / `mixed`) + what **not** to touch. On request it writes a
self-contained refactor spec — for a human or a model to execute.

> This is the lens that moved my own stuck project off dead center: it showed the wall was
> not in the idea and not in the model, but in one missing layer — and that it's fixable
> locally, without rewriting everything.

## 🕳️ Second Bottom — `/vtoroe-dno`

Sometimes you build something for one purpose, and later it turns out to have far more
functions and usefulness than was visible at the start — usefulness that only shows up
when you look at it a certain way. I wanted a lens that tunes Claude's thinking and gaze
exactly like that: to look at **already existing** projects and see more in them than they
were designed for — which other functions and goals they already serve.

**My push:** the story of how Google's search query logs — essentially production waste —
turned into its main asset. It's also a story of surveillance. So the lens has a mandatory
check: people's traces are put to use only in ways those people would agree to themselves.

**The metaphor:** *vtoroe dno* is Russian for a false bottom. A suitcase has the bottom
you see, and a second one you only find by knocking on it. A project's visible bottom is
the goal it was built for. The second one is what it has accumulated and learned to do
along the way.

The lens tears nothing down (that's `/fresh-view`) and fixes nothing (that's `/architect`
and `/rethink`). It goes through the **real files** — code, data, logs, caches, utility
scripts, test fixtures — and takes an inventory of what the project **accumulates,
produces on the side, knows, can do, and connects**. The core move: look at the thing,
not at its purpose.

It works in two passes: a **bold sweep** (two or three new roles for every item, nothing
filtered out yet) and a **strict knock test** (every finding needs evidence: a file path or
a number). "Sell it as SaaS," "build an API," "move it to another channel" with no ready
thing underneath is not a second bottom but a new feature or plain scaling; it goes to
"Filtered out."

**Examples of how it thinks:**
- A debug log written "just in case" turns out to be a ready labeled dataset: you can test
  or train a cheap model for the same narrow task on it.
- A file-parsing engine written for one program turns out to be a text cleaner for a
  neighboring project where the same thing is currently checked by hand.
- But "make a web version and sell subscriptions" is not a finding: it isn't in the files,
  it's a new feature.

The output: 🎯 **Intended** → 📦 **Inventory** → 🕳️ **Second bottom** (was → became,
evidence, who it serves, ethics) → 🗑️ **Filtered out** → ❔ **Unverified** → one
**cheapest check** of the best finding. With five or more findings or several projects,
it also makes an HTML map of the findings. The lens builds nothing on its own: the
decision is mine.

---

## Install

### Claude Code (desktop) — via marketplace
```
/plugin marketplace add bispeklolik/optika
/plugin install optika@optika
```

### Via the desktop UI
Customize → the `+` next to personal plugins → Create plugin and add marketplace →
Add from repository → `https://github.com/bispeklolik/optika`.

### Manually
Copy the contents of `skills/` into `~/.claude/skills/` and the contents of `commands/`
into `~/.claude/commands/`.

## License

MIT
