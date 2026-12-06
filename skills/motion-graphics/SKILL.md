---
name: motion-graphics
description: Load when designing or implementing motion — timing, easing curves, keyframes, After Effects workflows, UI micro-interactions, or reduced-motion handling.
---

# Motion Graphics Skill

Distilled from the Liquid Glass corpus + dedicated easing/motion research. Deep-reference the map at the end.

## Principles

1. **Timing and spacing are the grammar.** Timing = how many frames a move takes; spacing = where the in-betweens sit. Ease-in-out (spaced out at both ends) reads natural; ease-out (bunched in) reads snappy for UI entrances; linear only where constant speed is correct (tickers, progress under unknown duration).
2. **Easing is a curve, not a label.** Standard ease-in-out ≈ cubic-bezier(.42,0,.58,1) = 33% influence both sides. "Easy Ease" (F9) defaults to 33%; for snappy UI entrances, push incoming influence to ~70–90%. Ease-out for enter, ease-in for exit — never the reverse.
3. **One move, one job.** Composite (position + scale + opacity) only when the elements belong to one logical gesture; otherwise stagger by 30–60 ms with an ease-out ramp.
4. **Duration budgets:** micro-interactions 150–250 ms; page/layout transitions 250–450 ms; anything >500 ms needs progress feedback. Under ~100 ms reads instant; over ~300 ms reads sluggish for taps.
5. **Speed graphs over value graphs for feel:** shape the incoming influence (~70–75%) so objects arrive decisively and settle, like physical motion.
6. **Physicality beats decoration:** springs for direct manipulation (stiffness/damping tuned to mass), overshoot only on non-destructive arrivals, respect axis — motion should explain *what changed and where it went*.
7. **Reduced motion is a design variant:** keep state change, drop travel — fade/opacity-only, no parallax, no auto-playing loops. `reduce ≠ none`.
8. **Consistency across the product:** define a motion scale (durations × easings × distances) as tokens; a card spring and a menu spring must feel like the same physics.
9. **Performance:** animate `transform`/`opacity` only (16.6 ms frame budget at 60 fps); no layout-triggering properties in hot paths; respect `will-change` sparingly; Compositor-friendly SVG filters for liquid effects (Chromium-only today).
10. **Export hygiene:** .mogrt packages lock version, fonts, and expressions for handoff; verify alpha channels and frame rates against the target platform (web = sRGB, 60 fps).

## Workflows

### Designing a UI micro-interaction
1. Name the trigger and the state change (what does the user learn?).
2. Choose duration band (150/250/400) and easing role (enter=ease-out, exit=ease-in, emphasis=ease-in-out).
3. Define the reduced-motion variant first, not after.
4. Prototype at real device rate — record at 60 fps and scrub.
5. Tokenize into the motion scale; reuse, don't re-invent.

### After Effects → production
1. Build with named layers; expressions for repeatable behavior.
2. Speed graph pass (70–75% incoming influence on settles).
3. Check frame count × duration; kill anything off-budget.
4. Package .mogrt or export Lottie/webm with alpha as the pipeline requires.
5. Hand off with the motion spec: trigger, curve, duration, reduced variant.

## Checklists

- [ ] Motion has a stated purpose (orient / confirm / reveal / delight — pick one)
- [ ] Durations inside the band; >500 ms has progress feedback
- [ ] Enter = ease-out, exit = ease-in, reversed feels wrong to someone
- [ ] Reduced-motion variant exists and preserves state meaning
- [ ] Only transform/opacity animated in hot paths
- [ ] Motion tokens (duration, easing, distance) reused, no one-offs
- [ ] Staggers ≤60 ms steps so the group still reads as one action
- [ ] On real hardware, no dropped frames during the gesture

## Metrics

| Rule | Value |
|---|---|
| Frame budget (60 fps) | 16.6 ms (8.3 ms for 120 Hz) |
| Tap feedback | <100 ms; UI response <100–200 ms |
| Micro-interaction band | 150–250 ms |
| Transition band | 250–450 ms |
| Easy Ease default influence | 33% |
| Snappy UI incoming influence | 70–90% |
| Stagger step | 30–60 ms |
| Coachmark lift for gestures | 30–50% → 80–90% usage |

## Anti-patterns

- Linear easing on entrances/exits (mechanical, wrong).
- Animating layout properties (width/top/margin) in hot paths.
- Motion with no state meaning ("decorative bounce" everywhere).
- Deleting the reduced-motion path instead of simplifying it.
- Overshoot on destructive or blocking actions.
- Shipping timing that only works at one frame rate.

## Deep reference

- `docs/liquid-glass-design-guide.md` — search: `easing`, `motion`, `duration`, `reduced-motion`, `spring`, `keyframe`, `stagger`, `liquid glass` (Parts 1–60 for the glass motion vocabulary).
- Corpus blocks: Parts 1–140 (frame budgets, motion), 372–407 (component motion), 432–441 (platform motion rules).
