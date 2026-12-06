---
name: ui-design
description: Load when designing or reviewing interfaces — components, layout, typography, color, visual hierarchy, states, content, or design-system work.
---

# UI Design Skill

Distilled from the Liquid Glass Design Guide (fundamentals + components + content blocks). Deep-reference the corpus via the map at the end.

## Principles

1. **Hierarchy decides everything.** Hero → trust → proof → action. Primary CTA above the fold, sticky on mobile, repeated at natural decision points — but one primary action per viewport.
2. **Components have researched anatomy:** cards = 5 layers (container, media, content, meta, action); dropdowns fail at Baymard 82%/31% (label clarity); accordions 5–8 items; tooltips follow WCAG 1.4.13 (hoverable/dismissible, not the only path); modals cost ~23 min recovery — prefer inline.
3. **Defaults carry policy:** toggles default OFF for consent-y things, ON only for genuine conveniences; pre-select the safe/recommended option; "select all" must be explicit.
4. **Typography is measurable:** measure 45–75 chars, x-height ≥49–52 px for reading UI, pairing = one family two roles or a deliberate contrast pair, tabular numerals for data, scale steps 11–24 px for dense dashboards (six-step ladder).
5. **Color is a system:** ≤6 hues + lightness in OKLCH for data viz, APCA-verified text pairs, status colors paired with icon + label, palette tested in dark without re-deriving.
6. **States are the product:** every component ships default/hover/focus/active/disabled/loading/error/empty. Skeletons (2.29–2.82 s tolerance) beat spinners; progress must be honest (indeterminate ≠ fake %).
7. **Status must be legible at a glance:** badges (99+ cap), steppers (4 states max visible), snackbars for reversible toasts with Undo — undo beats confirm for reversible actions.
8. **Navigation depth is bounded:** breadcrumbs 3–7, hamburger costs 27/48/50% (+106% task time vs visible nav in NN/g), sticky headers 56–64 px, every page reachable in ≤3 clicks or a good search.
9. **Content is UI:** 70–80 char line lengths, active voice, error messages that say what happened + what to do, microcopy A/B tested (single words move conversion).
10. **Evidence beats taste:** Von Restorff 15–40% lift for the isolated element, endowed progress 34% vs 19%, peak-end shapes recall — design the moments, not just the screens.

## Workflows

### Designing a new screen
1. Write the one-sentence job + success metric.
2. Sketch state matrix (empty/loading/populated/error/offline/permission-denied) *before* visual design.
3. Lay out hierarchy with real content (no lorem) at mobile width.
4. Apply tokens only — no one-off values.
5. Annotate behavior: what's animated, what's optimistic, what's irreversible.
6. Run the checklist; test with 5 users on the top task.

### Design review
- State matrix complete? → hierarchy test (squint test) → contrast pass (APCA) → content pass (real strings) → motion pass (reduced-motion) → handoff annotations complete?

## Checklists

- [ ] All 8 component states designed
- [ ] One primary CTA per viewport; label is a verb + object
- [ ] Contrast verified with APCA (not eyeballed)
- [ ] Real content, real numbers, real edge cases (long names, 0 items, 999 items)
- [ ] Empty states have a next action, not just an illustration
- [ ] Errors inline + announced; data preserved
- [ ] Focus order and skip paths documented
- [ ] Responsive: 320 px → desktop with no horizontal scroll
- [ ] Dark theme verified (if shipped)
- [ ] Reduced-motion variant specified

## Metrics

| Pattern | Evidence |
|---|---|
| Endowed progress | 34% vs 19% completion |
| Peak-end influence on recall | r ≈ 0.581 |
| Von Restorff isolation lift | 15–40% |
| Visible nav vs hamburger | +106% task time for hamburger |
| Carousel vs static hero | 40.53% vs 2.06% click-through |
| Ratings impact | +0.12 stars; negative reviews −86% weight |
| Loading tolerance | 2.29–2.82 s before abandonment behavior |
| Progressive disclosure | 80% task completion improvement |
| Tooltips | WCAG 1.4.13 compliance required |

## Anti-patterns

- Spinners with no context after ~1 s; fake progress bars.
- Modals for confirmations of reversible actions (use Undo).
- Carousels for hero messaging; accordions past 8 items.
- Color-only status; placeholder-as-label; icon-only without accessible name.
- "Clever" but opaque labels ("From the Garden") when plain words work.
- Stock photos where real product/content should be.

## Deep reference (`docs/liquid-glass-design-guide.md`)

Search: `cards`, `dropdown`, `accordion`, `snackbar`, `skeleton`, `badge`, `tooltip`, `measure`, `APCA`, `OKLCH`, `empty state`, `wizard`.
Blocks: Parts 1–140 (fundamentals), 141–293 (behavior/content), 372–431 (components).
