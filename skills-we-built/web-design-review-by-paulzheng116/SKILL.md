---
name: web-design-review-by-paulzheng116
description: >-
  Review a web frontend interface and produce a structured design suggestion
  document (Markdown) focused on accessibility (a11y), with supporting feedback
  on visual hierarchy, typography, color, layout, and interaction. Use this
  skill whenever the user wants a design review, design critique, a11y audit,
  UI/UX feedback, or asks "how can I improve this page/component" — given a URL,
  a screenshot, an HTML/CSS/React file, or a live dev server. Trigger even when
  the user doesn't say the word "review" but clearly wants their web UI
  evaluated or improved.
---

# Web Design Review

Produce a clear, actionable **design suggestion document** for a web interface.
The document leads with **accessibility (a11y)**, because a11y problems are the
most expensive to retrofit and the easiest for designers to overlook — but it
also covers the visual and interaction issues that shape the everyday feel of
the page.

The goal is not to list every nitpick. It is to give the user a prioritized,
specific set of changes they can act on, each tied to *why* it matters and
*what* to do about it.

## Inputs you might get

The user may hand you any of these. Adapt — don't demand a specific format.

- **A URL** — fetch it (WebFetch) and, if a browser tool is available, render it
  to inspect computed styles, focus order, and contrast.
- **A screenshot / image** — read it visually. You can assess layout, hierarchy,
  spacing, and color, but you cannot verify semantic HTML or keyboard behavior;
  say so in the document rather than guessing.
- **Source files (HTML/CSS/JSX/TSX/Vue)** — read them. This is the richest
  input: you can check semantics, ARIA, contrast ratios from declared colors,
  focus management, and responsive rules directly.
- **A running dev server** — if you can drive a browser, tab through the page,
  resize it, and check states (hover/focus/error/empty).

If the input is thin (e.g. just a screenshot), still deliver a useful review,
but be explicit about what you could and couldn't verify.

## How to work

1. **Understand the intent of the screen first.** Who uses it, what's the
   primary action, what's the one thing that must succeed. A review that ignores
   the screen's job produces generic advice. State this intent in one sentence
   at the top so the user can confirm you understood.

2. **Do the a11y pass with real checks, not vibes.** Where you have source or a
   live page, verify rather than assume. See `references/a11y-checklist.md` for
   the full checklist and how to actually test each item (contrast math, focus
   order, semantic landmarks, etc.). Compute contrast ratios when you have the
   colors — don't eyeball them.

3. **Then the visual & interaction pass.** Hierarchy, typography scale, spacing
   rhythm, alignment, color usage, and the states people actually hit (focus,
   hover, loading, empty, error). See `references/visual-checklist.md`.

4. **Prioritize ruthlessly.** Every finding gets a severity. A blocker (e.g.
   form inputs with no labels, 2:1 contrast on body text) outranks a polish item
   (e.g. inconsistent corner radii). The user should be able to read only the
   blockers and still get most of the value.

5. **Write the document** using the structure below.

## Document structure

Always produce a Markdown document with this shape. Keep it skimmable — the user
should be able to triage in 30 seconds.

```markdown
# Design Review — [screen / component name]

**What this screen is for:** [one sentence — the primary job of the UI]
**Reviewed from:** [URL / screenshot / source files] — [what you could and couldn't verify]

## Summary
[2–4 sentences. The headline: is it shippable, and what are the 1–2 things that
matter most? Lead with accessibility if that's where the biggest risk is.]

## Findings

### 🔴 Blockers
[Things that exclude users or break the primary task. a11y violations that fail
WCAG AA, unlabeled inputs, keyboard traps, unreadable contrast.]

- **[Short title]** — [what's wrong] · *Why:* [who it hurts / what breaks] ·
  *Fix:* [specific, concrete change — ideally a code or value suggestion]

### 🟡 Improvements
[Real problems that degrade the experience but don't exclude anyone:
hierarchy, spacing rhythm, weak affordances, missing states.]

### 🟢 Polish
[Nice-to-haves: consistency, refinement, delight.]

## Quick wins
[A short bullet list of the 3–5 highest-leverage, lowest-effort fixes, pulled
from the findings above. This is what a busy user reads first.]
```

### Writing each finding

A finding is only useful if it's specific and actionable. Three parts, every
time: **what** is wrong, **why** it matters (tie it to a real user or a
standard), and **how** to fix it (a concrete value, snippet, or pattern — not
"improve the contrast" but "bump `#9aa0a6` on white to at least `#6b7178` to
reach 4.5:1").

Avoid:
- Generic advice that would apply to any page ("add more whitespace").
- Stacking ten low-severity nits while burying a blocker.
- Prescribing a total redesign — respect the existing direction and improve
  within it unless the user asked for a rethink.

## Severity rubric

- **🔴 Blocker** — excludes users or breaks the primary task. Most WCAG AA
  failures live here (contrast below 4.5:1 on body text, missing form labels,
  keyboard-inaccessible controls, content that only conveys meaning via color).
- **🟡 Improvement** — degrades usability or clarity for many users but doesn't
  hard-block: weak visual hierarchy, missing error/empty states, cramped touch
  targets, inconsistent spacing.
- **🟢 Polish** — refinement that raises quality: micro-alignment, consistent
  radii, hover/transition niceties.

## Reference files

- `references/a11y-checklist.md` — the accessibility checklist, WCAG AA targets,
  and how to actually test each item (contrast math, keyboard, semantics, ARIA).
  Read this before the a11y pass.
- `references/visual-checklist.md` — visual hierarchy, typography, color,
  spacing, and interaction-state checklist. Read this before the visual pass.
