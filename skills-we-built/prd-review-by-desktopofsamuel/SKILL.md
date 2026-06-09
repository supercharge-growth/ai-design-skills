---
name: prd-review-by-desktopofsamuel
description: >-
  Evaluate a PRD from the end-user perspective — expectations, feedback questions,
  and design-readiness across auth, jurisdiction, localisation, time-based flows,
  and logic. Writes prd-reviews/{slug}-review.md. Use when the user says "review
  this PRD", "is this ready for design", "prd review", or shares requirements before
  design kickoff.
---

# PRD Review

Reviews a PRD as an end-user advocate before design starts. Surfaces what users will expect, questions for stakeholders, and whether the plan is ready to design — then **always writes** `prd-reviews/{slug}-review.md`.

## Quick start

> User says: "Review this PRD for the checkout campaign feature."
> Skill scales depth to PRD size, applies relevant lenses only, writes the review file, and ends with **exactly three** grounding questions for PM async handoff.

## Inputs

- PRD text, doc link, or pasted requirements
- Optionally: target user, market, launch date, platforms
- Depth signals: *"quick check"* → brief; *"deep review"* → full template on applicable lenses

If the primary user is unstated, infer from the PRD once — do not ask unless the review would change materially.

## Workflow

1. **Read the PRD** — infer feature name, derive kebab-case `slug`, gauge size and granularity.
2. **Calibrate depth** — match output to PRD, not a fixed checklist:
   - **Small** (one-liner, single tweak): short review; only lenses that matter; three tight questions may be the bulk of the output.
   - **Medium**: standard sections for applicable lenses.
   - **Large**: focus on the flow the user named; note unchecked sections.
   - Honor explicit *"quick check"* or *"deep review"* over auto-calibration.
3. **Review through applicable lenses** — skip irrelevant ones as `N/A — not in scope` with one-line reason. No quota — apply each lens only when the PRD touches it. Logic depth scales with flow complexity (label change ≠ full edge-case matrix).
4. **Draft feedback questions** — tagged [PM] [Legal] [Eng]; specific and answerable.
5. **Verdict** — `Ready for design` | `Ready with caveats` | `Not ready` with blockers (from **applicable** lenses only).
6. **Three grounding questions** — exactly three in the file for async PM handoff. Interactive follow-up only if the user asks (*"help me answer these"*, *"let's work through these"*).
7. **Write file** — always save to `prd-reviews/{slug}-review.md` (see below). Summarize in chat with file path and verdict.

### The three grounding questions

Pick the three highest-leverage gaps. Each must:

- Reference something **specific** in the PRD
- Be answerable in **one sentence or a simple either/or**
- Unlock a **design decision** — not explore nice-to-haves

Default: questions sit in the file under **Questions for PM** — designer sends async. If the user wants to work through them live, ask **one at a time**, then append answers under `## Answers` in the same file.

See [references/review-lens.md](references/review-lens.md) for lens detail and depth examples.

## Review lenses

Apply when relevant; otherwise `N/A — {reason}`.

### 1. Pre-login / Post-login

Auth split, session loss, account-creation triggers. Flag features that behave differently by auth state but are described once.

### 2. License and jurisdiction

Geo availability, age/eligibility, regulatory copy, regional feature variance. Flag "global launch" with no rules.

### 3. Localisation

Language, currency, name/address conventions, writing direction. Flag Western-default forms for all locales.

### 4. Time-based flows (e.g. campaigns)

Before / during / after states and boundary moments (timezone, mid-flow cutoffs). Flag campaign spec'd only for "during".

### 5. Logic — happy path and edge cases

Happy path plus errors, empty states, failures, rule conflicts — **depth matches PRD complexity**, not a fixed matrix every time.

## Design-readiness criteria

| Verdict | When |
|---------|------|
| **Ready for design** | Applicable lenses covered or explicitly out of scope; no blockers |
| **Ready with caveats** | Minor gaps; designer can start while 1–2 questions resolve in parallel |
| **Not ready** | Blocker gaps in applicable lenses (auth, jurisdiction, time boundaries, core logic) |

## File output

**Always write** after every review:

```
prd-reviews/
└── {slug}-review.md     # e.g. summer-campaign-checkout-review.md
```

Use [assets/review-template.md](assets/review-template.md). Derive slug from feature name (`Summer Campaign Checkout` → `summer-campaign-checkout`).

### Frontmatter (required)

```yaml
---
feature: Summer Campaign Checkout
slug: summer-campaign-checkout
reviewed: 2026-06-06
verdict: Ready with caveats
depth: standard          # brief | standard | deep
---
```

### Re-review / history

If `prd-reviews/{slug}-review.md` already exists:

1. Move the current review body (everything below frontmatter) into `## Review history`, prefixed with `### {previous reviewed date} — {previous verdict}`.
2. Write the new review as the main body with updated frontmatter.
3. Keep at most the **last 3** history entries; drop oldest.

Do not create date-prefixed duplicate files.

### Interactive answers

When the user works through the three questions live, append:

```markdown
## Answers

### {date}
1. **{Topic}:** {User or PM answer}
2. …
3. …
```

## Output format

Scale sections to depth. Brief reviews may omit empty lens subsections.

```markdown
---
feature: …
slug: …
reviewed: YYYY-MM-DD
verdict: Ready for design | Ready with caveats | Not ready
depth: brief | standard | deep
---

## PRD Review — {feature}

**Primary user:** …
**Blockers:** …

### End-user expectations
(Applicable lenses only — omit or one-line N/A for others)

### Gaps by lens
#### {Lens name}
- **Expectation:** …
- **PRD says:** …
- **Gap:** 🔴 blocker | 🟡 clarify | 🟢 covered | ⚪ N/A — {reason}

### Questions for feedback
1. [PM] …

### Three questions to make this real
1. **{Topic}:** {Question}
   - *Why this matters for design:* …
2. …
3. …

### Recommended next steps
- …

## Review history
(Previous reviews if re-run)
```

## When NOT to use

- Mockups / visual feedback → design-critique
- Write a PRD from scratch → out of scope
- Technical architecture review → out of scope
- Non-UI internal changes (e.g. API rate limits) → out of scope

## Edge cases

- **One-liner PRD:** Brief depth; applicable lenses only; verdict may be `Ready with caveats`; three questions are the highest-value output.
- **Huge PRD:** Deep review on named flow only; list unchecked sections.
- **Extra questions:** Put overflow under "Questions for feedback"; keep "Three questions to make this real" at exactly three.
- **User is PM and wants live session:** Switch to one-question-at-a-time; write answers to file.

## Additional resources

- Lens detail, N/A examples, depth tiers: [references/review-lens.md](references/review-lens.md)
