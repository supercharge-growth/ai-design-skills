# Accessibility (a11y) Checklist

The target is **WCAG 2.1 Level AA** unless the user states otherwise. Don't just
assert pass/fail — where you have source or a live page, *verify*. Where you only
have a screenshot, mark items as "could not verify" rather than guessing.

## Table of contents
1. Color & contrast
2. Text & readability
3. Semantics & structure
4. Keyboard & focus
5. Forms & labels
6. Images & media
7. Motion & timing
8. ARIA (use sparingly)

---

## 1. Color & contrast

- **Body text** needs a contrast ratio of **≥ 4.5:1** against its background.
- **Large text** (≥ 24px, or ≥ 18.66px bold) needs **≥ 3:1**.
- **UI components & graphical objects** (icons, input borders, focus rings,
  chart segments that carry meaning) need **≥ 3:1** against adjacent colors.
- **Compute it, don't eyeball it.** Contrast ratio = (L1 + 0.05) / (L2 + 0.05),
  where L is relative luminance. For each sRGB channel c in {R,G,B} normalized to
  0–1: if c ≤ 0.03928, c' = c/12.92, else c' = ((c+0.055)/1.055)^2.4. Then
  L = 0.2126·R' + 0.7152·G' + 0.0722·B'. When you have hex colors from the
  source, calculate the actual ratio and report it. If helpful, write a tiny
  script to batch-check every text/background pair you found.
- **Don't rely on color alone** to convey meaning (e.g. red/green status, links
  distinguished only by color). Pair color with text, an icon, underline, or
  shape. This is a common 🔴 blocker.

## 2. Text & readability

- Text should be resizable to **200%** without loss of content or function —
  check for fixed-height containers with `overflow: hidden` around text.
- Avoid setting font sizes in `px` that prevent user scaling where `rem`/`em`
  would respect user preferences; flag hardcoded tiny sizes (< 12px body text).
- Line length, line-height (≥ 1.5 for body), and paragraph spacing affect
  readability — note egregious cases (very long measure, tight leading).

## 3. Semantics & structure

- **One `<h1>`** per page; headings descend without skipping levels (no h2 → h4).
  Screen-reader users navigate by heading.
- Use **landmarks**: `<header>`, `<nav>`, `<main>`, `<footer>` — or equivalent
  roles. There should be exactly one `<main>`.
- Use the **right element for the job**: `<button>` for actions, `<a href>` for
  navigation. A `<div onclick>` is not keyboard-operable or announced — flag it.
- Lists are `<ul>/<ol>/<li>`; tabular data is a `<table>` with `<th scope>`.

## 4. Keyboard & focus

- **Everything interactive must be reachable and operable by keyboard alone.**
  Tab to it, activate with Enter/Space. No mouse-only controls.
- **Visible focus indicator** on every focusable element — never
  `outline: none` without a replacement. The focus ring needs ≥ 3:1 contrast.
- **Logical focus order** that follows the visual/reading order. Avoid positive
  `tabindex`.
- **No keyboard traps** — focus must be able to leave any widget (especially
  modals; verify Esc closes and focus returns to the trigger).
- Modals/dialogs should trap focus *within* while open and restore it on close.
- Provide a **skip-to-content** link if there's significant nav before `<main>`.

## 5. Forms & labels

- **Every input has a programmatic label** — a `<label for>`, `aria-label`, or
  `aria-labelledby`. Placeholder text is **not** a label. Missing labels are a
  frequent 🔴 blocker.
- Group related controls with `<fieldset>` + `<legend>` (radios, checkboxes).
- **Errors** are announced and tied to the field (`aria-describedby`,
  `aria-invalid`), described in text (not color alone), and explain how to fix.
- Required fields are marked in text/`aria-required`, not just with a red `*`.
- Touch targets ≥ **24×24px** (WCAG 2.2 AA), ideally 44×44px for primary actions.

## 6. Images & media

- Informative images need meaningful **`alt`** text; decorative images use empty
  `alt=""` so they're skipped. Flag missing alt and unhelpful alt ("image1.png").
- Icon-only buttons need an accessible name (`aria-label`).
- Video/audio needs captions/transcripts (note if absent, but it's context-
  dependent).

## 7. Motion & timing

- Respect **`prefers-reduced-motion`** for non-essential animation.
- Avoid content that **flashes more than 3×/second** (seizure risk — blocker).
- No content that auto-updates or times out without a way to pause/extend.

## 8. ARIA (use sparingly)

- **The first rule of ARIA is don't use ARIA** when a native element does the
  job. A `<button>` beats `<div role="button" tabindex="0">`.
- Flag misused ARIA: wrong roles, `aria-hidden` on focusable content, redundant
  roles on semantic elements.
- Dynamic updates that users must know about belong in a **live region**
  (`aria-live`) — e.g. async validation, toast notifications, search results
  count.

---

## What to report when you can't verify

If you only have a screenshot, you can still assess **contrast** (sample the
pixels), **color-only signaling**, **visible focus** (if a focus state is
shown), **text size**, and **target size**. You **cannot** verify semantics,
keyboard operability, labels, or ARIA — list these as "Not verifiable from a
screenshot; recommend checking the source / live page" so the user knows the
review's coverage.
