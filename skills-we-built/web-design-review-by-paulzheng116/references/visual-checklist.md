# Visual & Interaction Checklist

This supports the accessibility pass. a11y keeps users from being excluded;
these items shape how good the experience feels for everyone. Apply judgment —
respect the existing design direction and improve within it.

## Table of contents
1. Visual hierarchy
2. Typography
3. Color & theme
4. Spacing & layout
5. Interaction states
6. Responsive behavior

---

## 1. Visual hierarchy

- Is the **primary action** the most prominent thing on the screen? There should
  usually be exactly one primary button per view; competing primaries dilute it.
- Does the eye land where the screen's job wants it to? Use size, weight, color,
  and position to rank importance. Flag pages where everything shouts equally.
- Group related things and separate unrelated things (proximity, dividers,
  cards). Ungrouped fields and uniform spacing read as a flat wall.

## 2. Typography

- A clear **type scale** (e.g. ~1.2–1.33 ratio) rather than many arbitrary
  sizes. Flag a page using 8 different font sizes with no system.
- Limit weights/styles; use weight and size — not all-caps or color — to signal
  hierarchy where possible.
- Body text ~14–18px with line-height ≥ 1.5; comfortable measure (~45–75 chars).
- Consistent alignment; avoid centering long-form text.

## 3. Color & theme

- A restrained palette: a primary/accent, neutrals, and semantic colors
  (success/warning/error). Flag palettes where many hues compete with no role.
- Accent color reserved for actions/emphasis, not sprayed everywhere (which
  removes its emphasis).
- Sufficient surface separation in both light and dark themes if both exist.
- (Contrast itself lives in the a11y checklist — coordinate, don't duplicate.)

## 4. Spacing & layout

- A consistent **spacing scale** (e.g. 4/8px steps). Random margins (13px, 17px)
  are a tell that there's no system — suggest snapping to a scale.
- Consistent alignment to a grid; flag elements off by a few px.
- Adequate breathing room around dense content; adequate padding inside
  containers and buttons.
- Consistent corner radii, border treatments, and elevation/shadow usage.

## 5. Interaction states

Designs are often only drawn in the "happy, full" state. Check the states people
actually hit:

- **Hover / active / focus** for interactive elements (focus also in a11y).
- **Loading** — skeletons or spinners; does the layout jump when content lands?
- **Empty** — first-run / no-data states with guidance, not a blank void.
- **Error** — failed loads, validation, network errors, with a way to recover.
- **Disabled** — visually distinct and explained if non-obvious.
- **Overflow** — long names, many items, small screens — does it break?

Missing error/empty states are commonly 🟡 Improvements (sometimes 🔴 if the
primary task can dead-end).

## 6. Responsive behavior

- Does the layout hold from ~320px up to wide desktop? Flag horizontal scroll,
  overlapping elements, or content cut off.
- Touch targets and spacing adequate on small screens (see a11y target size).
- Reflow rather than shrink: columns stack, nav collapses sensibly.
- Images and media scale without distortion or overflow.
