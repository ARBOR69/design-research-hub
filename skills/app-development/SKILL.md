---
name: app-development
description: Load when building or reviewing native or cross-platform mobile apps — screens, navigation, offline, push, gestures, platform conventions, store submission.
---

# App Development Skill

Distilled from the Liquid Glass Design Guide (Parts 432–441 + verticals). Deep-reference the corpus via the map at the end.

## Principles

1. **Platform conventions are the baseline, not the ceiling.** Tab bars: 3–5 items with a visible label ladder, ≥56 dp, state preserved across launches. App icons: 60 real pixels drawn for the OS squircle, opaque, no text, exported at all 8 sizes.
2. **Keyboards are input surfaces:** set `inputmode` + `enterkeyhint` + correct `type` + autocomplete tokens — four attributes on every text field. Next/Go/Submit must advance the actual flow.
3. **Gestures need onboarding:** raw swipe/back usage sits ~30–50% until coached; peek + coachmark lifts to ~80–90%. Always provide a visible control equivalent (Clear button beat swipe 50-vs-19 in research).
4. **Type has no minimum size rule — it has WCAG:** four success criteria apply (contrast, resize, reflow at 320 px, zoom 200%). Design type ramps that survive 200% text scaling without clipping.
5. **Dark mode is a first-class theme:** NN/g evidence favors light for reading-heavy tasks; when shipping dark, use ~#121212 not pure black, check halation on OLED, and never ship a half-inverted screen.
6. **Reduced motion ≠ no motion:** shorten and simplify; preserve spatial meaning. Gate with `prefers-reduced-motion` + platform equivalents.
7. **Offline is a state, not an error:** local write queue with idempotency, conflict UI (last-write-wins per property with visible attribution), sync indicators, and content that reads well from cache. Travel/local contexts expect it.
8. **Push earns its keep or gets cut:** opt-in rates ~7.9% average; transactional beats promotional; first-open permission prompt only after value demonstration; deep-link every notification to a real state.
9. **Images:** progressive formats (AVIF→WebP→JPEG), explicit dimensions (CLS), `sizes` to avoid retina traps, eager only for LCP.
10. **Store readiness:** screenshots that show the flow not the device, copy localized, privacy nutrition labels accurate, review the beta path (behavior can contradict docs — verify per beta).

## Workflows

### New screen
1. Define the one job of the screen and the state machine (empty/loading/populated/error/offline).
2. Design for thumb reach: primary actions in the lower third, ≥44×44 pt targets (sweaty-hand contexts want more).
3. Wire real data shapes; add optimistic updates with rollback where safe.
4. Add deep link entry; verify back/restore behavior.
5. Run checklist; test on a physical device, not just simulator.

### Release
- Feature-flag the rollout (kill-switch ready, never 0→100), canary first, monitor crash-free sessions and the north-star event before full exposure.

## Checklists

- [ ] Tab bar 3–5 items, labels visible, state restored
- [ ] Every text field has type + inputmode + enterkeyhint + autocomplete
- [ ] All touch targets ≥44×44 pt; spacing prevents mis-taps
- [ ] Offline queue + conflict UI shipped (or explicitly out of scope)
- [ ] Notifications deep-link to a specific state
- [ ] Reduced-motion path preserves meaning
- [ ] Dynamic type / 200% zoom doesn't clip or overlap
- [ ] Images sized; no CLS from media
- [ ] Kill-switch flag exists for the headline feature
- [ ] Physical-device pass on the top 3 flows

## Metrics

| Metric | Target |
|---|---|
| Tab items | 3–5 |
| Touch target | ≥44×44 pt (Apple), 48 dp recommended (Material) |
| Cold start | <2 s perceived with skeleton/restore |
| Push opt-in | ~7.9% benchmark — beat it with value-first prompts |
| Crash-free sessions | ≥99.5% |
| Gesture discoverability | coachmark → 80–90% usage |
| Notification deep-link rate | every notification, 100% |

## Anti-patterns

- Gesture-only critical actions with no visible affordance.
- Permission prompts on first launch before any value.
- Pure-black (#000) dark themes with high-contrast text (halation).
- Silent sync conflicts that overwrite user work.
- Store screenshots full of marketing copy instead of UI.
- Treating "works in simulator" as device-tested.

## Deep reference (`docs/liquid-glass-design-guide.md`)

Search: `tab bar`, `app icon`, `inputmode`, `gesture`, `reduced-motion`, `dark mode`, `push`, `offline`, `foldable`, `widget`, `voice`, `upload`.
Blocks: Parts 432–441 (platform), 408–431 (mobile commerce patterns), 294–371 (vertical flows).
