# PRD review lens — reference

## Lens scope — apply when relevant

Do **not** force all five lenses on every PRD. Mark irrelevant lenses:

```markdown
#### Time-based flows
- **Gap:** ⚪ N/A — no dates, campaigns, or time-bound behavior in PRD
```

Blockers only come from **applicable** lenses. A settings toggle can be "Ready for design" with jurisdiction N/A.

## Depth tiers

| Tier | When | Output |
|------|------|--------|
| **Brief** | One-liner, copy tweak, single UI change | ½ page; 1–2 lenses; three questions carry the review |
| **Standard** | Feature-level PRD, one flow | Applicable lenses with gap table |
| **Deep** | Multi-flow, multi-market, campaign | Full template on named flow; note unchecked sections |

Signals: user says *"quick check"* → brief. *"Deep review"* → deep. Otherwise agent judges from PRD length and complexity.

Logic depth scales too — *"Change button label"* needs error copy, not a five-state matrix.

## Pre-login / Post-login

**End-user mental model:** "Can I do this without signing up? Will my stuff still be here after I log in?"

Examples to flag:

| PRD says | User will expect | Question |
|----------|------------------|----------|
| "Users can checkout" | Guest checkout OR clear signup step | Is guest checkout in scope? |
| "Save to wishlist" | Works after login; before login → prompt or local-only? | What happens to wishlist items pre-login? |
| "Personalised homepage" | Empty or generic before login | What does pre-login home show? |

## License and jurisdiction

**End-user mental model:** "Is this for me? Am I allowed to use this where I live?"

Examples:

| Gap | Design impact |
|-----|---------------|
| No geo list | Need blocked-state screen, VPN edge case |
| Age gate mentioned, no flow | Modal vs hard block vs parental flow |
| Gambling / health / finance product | Disclaimer placement, responsible-use patterns |

## Localisation

**End-user mental model:** "This looks wrong" when format doesn't match their locale.

Checklist beyond translation:

- Currency: `HK$1,234.50` vs `$1,234.50 HKD` — which convention?
- Names: single "Full name" fails for markets that need family/given split
- Addresses: JP postal code lookup vs US ZIP+4 vs free-form
- RTL: mirrored nav, not just flipped text; numbers often stay LTR

## Time-based flows

**End-user mental model:** "Why does this look different today?" or "The sale ended but I still see the banner."

Three states minimum for campaigns:

```
BEFORE          DURING           AFTER
teaser /        full promo /     archive /
countdown       eligibility      standard pricing /
waitlist        urgency UI       redirect / messaging
```

Boundary questions designers need answered:

- Which timezone defines start/end?
- User in flow at T+0: grace period or hard cut?
- Cached pages / push notifications after end?

## Logic — happy path and edge cases

**End-user mental model:** "It just worked" (happy) vs "What do I do now?" (edge).

Minimum edge set for any flow:

| State | User need |
|-------|-----------|
| Empty | What to do first |
| Invalid input | Fix without losing work |
| Partial success | What completed, what didn't |
| No permission | Why blocked, how to get access |
| System error | Retry, contact support |

## Three grounding questions — pattern library

Use these patterns; adapt to the specific PRD:

1. **State transition:** "When {event} happens, does the user see {A} or {B}?"
2. **Auth split:** "Can a logged-out user {action}, and if they log in mid-flow, is {data} preserved?"
3. **Time boundary:** "At campaign end, does {element} change immediately or after the user's session ends?"
4. **Locale default:** "If we can't detect locale, do we default to {X} language and {Y} currency?"
5. **Rule conflict:** "If {rule A} and {rule B} both apply, which wins?"

Pick three that unblock the highest-risk screens. Never ask all five.

## Readiness examples

**Ready for design:** Checkout PRD defines guest vs logged-in paths, error states, and payment failure — jurisdiction noted as "HK only v1".

**Ready with caveats:** Campaign during-state fully spec'd; before/after assumed — designer starts during-state mockups while PM confirms teaser.

**Not ready:** "Multi-market launch" with no jurisdiction list, no address fields, no auth model.

## File and re-review

- Path: `prd-reviews/{slug}-review.md`
- Re-review: archive previous body under `## Review history` (max 3 entries)
- Three questions default to async PM handoff; live walkthrough → append `## Answers`
