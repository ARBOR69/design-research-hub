---
name: app-development
description: "Load when building or reviewing native or cross-platform mobile apps — iOS 26/27 and Android 16 conventions, navigation, offline-first sync, push, gestures, foldables, or store submission. Use when the task mentions mobile, tab bars, predictive back, outbox sync, or app UX."
license: MIT
metadata:
  version: "2.0"
  corpus: "liquid-glass-design-guide Parts 294-441"
---

# App Development Skill

Distilled from the Liquid Glass Design Guide (Parts 432–441 + verticals) + 2026 platform research. Deep-reference the corpus via the map at the end.

## Principles

1. **Platform conventions are the baseline, not the ceiling.** Tab bars: 3–5 items with visible labels, ≥56 dp, state preserved across launches; past five sections use a "More" tab. App icons: 60 real pixels drawn for the OS squircle, opaque, no text, all sizes exported.
2. **Thumb-zone geometry (Fitts-style 2026 data):** accuracy is ~7 mm at screen center, ~9 mm at edges, ~12 mm in corners. Three zones on a 6-inch phone: **bottom third = primary** (CTA bottom-center, 16 px above safe-area inset), middle = secondary, top = informational only. Destructive actions off-center or behind a confirmation sheet, never under the resting thumb. Targets: 44×44 pt iOS, 48×48 dp Android with ~8 dp gaps (24×24 CSS px is the WCAG legal floor, not a design target).
3. **iOS 26/27 Liquid Glass:** glass is for controls and navigation, never the content layer, and sparingly — overuse distracts (Apple HIG). iOS 27 (WWDC Jun 2026) corrected readability: more diffusion on busy content, a system-wide transparency slider, and material compliance with Reduce Transparency / Increase Contrast. NN/g's verdict on the iOS 26 tab bar: cramped, search button crowds labels, text on translucency hurts legibility. Test with Reduce Transparency + Increase Contrast on.
4. **Android 16 (API 36) hard rules:** edge-to-edge can't be opted out; predictive back with destination preview is on by default (don't intercept back except unsaved-changes prompts — grabbing every back press kills the animation); orientation/resize locks ignored on ≥600 dp displays (games exempt); Play required API 36 for updates since **Aug 31, 2026**. Design by **window size class**, not device: compact <600 dp, medium 600–840, expanded 840–1200 (+large/xlarge). Material 3 Expressive: 46 studies / 18,000 participants found key UI spotted up to **4× faster**; bottom app bar deprecated for docked/floating toolbars.
5. **Word-oriented design:** comprehension on a phone is roughly twice as hard — be more severe cutting text for mobile than desktop; typography as primary interface, glanceable labels, mixed case for reading, no condensed fonts for critical actions.
6. **Offline is a state, not an error — the architecture has a name:**
   - **Transactional outbox:** every mutation writes domain row + outbox entry in *one* transaction (op, table, payload, `mutation_id` UUID, attempts, status).
   - **Client-generated IDs** (UUID v4/v7) — server-assigned IDs break offline-created records and their references.
   - **Version + base_version** per record from release one — they cannot be retrofitted.
   - **Soft deletes (tombstones)** + delta sync via opaque cursor from a server sequence (not timestamps — clock drift and same-millisecond commits lose rows).
   - **Conflict policy per data type:** field-level merge as default, LWW fallback with *server* ordering (never device clocks), ask-the-user for high-stakes fields (payment, dose, legal), CRDTs only for genuinely collaborative text/counters. On conflict: drop stale outbox entries for that row, push the merge as one new change on the server's current version.
   - **Idempotency keys** on every retry (server dedups); exponential backoff + jitter (1→2→4→8 s…5 min ceiling); sync triggers on start/foreground/connectivity event with debounce — "connected" ≠ request will succeed.
   - **UI:** `sync_status` local column → "not synced yet" / conflict badges; never blind-overwrite pending local edits on pull.
7. **Gestures need onboarding:** raw swipe/back usage ~30–50% until coached (peek + coachmark → ~80–90%). Always provide a visible equivalent (Clear beat swipe 50-vs-19). Predictive Back's peek removes "where am I going?" hesitation — lean on it.
8. **Type has no minimum size rule — it has WCAG:** four criteria (contrast, resize, reflow, zoom). Android font scale goes to 200% (Android 14+) — text must wrap, not clip; size in **sp, never dp**; avoid fixed container heights (OEMs can change the default system font — Android 18 beta).
9. **Push earns its keep:** opt-in ~7.9% average benchmark; transactional > promotional; permission asks in context (tied to the feature just tapped), never at launch; deep-link every notification to a real state. One screen = one job; any primary feature in ≤3 taps; search becomes mandatory past ~30 destinations.
10. **Store & release readiness:** feature-flag the rollout with a tested kill-switch, canary first; screenshots show the flow not the device; privacy labels accurate; Apple's Accessibility Nutrition Labels (VoiceOver, Larger Text 200%+, Dark Interface, Sufficient Contrast, Reduced Motion — you may only claim a feature if *all common tasks* work with it); verify per beta — shipped docs have contradicted behavior.

## Workflows

### New screen
1. One-sentence job + success metric; state machine first (empty/loading/populated/error/offline/permission-denied).
2. Grayscale wireframes; most-used actions in lower/middle reach; color last.
3. Real data shapes; optimistic updates with rollback where safe.
4. Deep link entry; back/restore behavior verified on device.
5. Physical-device pass on the top 3 flows with Larger Text + Reduce Motion + Reduce Transparency ON.

### Going offline-first (incremental, per Android guidance)
One high-value feature reads local → add outbox + push → add pull with cursor + tombstones → decide per-field conflict rules *with tests* → surface sync status in UI → expand to the next feature.

### Release
Flag → canary → watch crash-free sessions (≥99.5%) + the north-star event → full exposure. Never 0→100.

## Checklists

- [ ] Tab bar 3–5 items, labels visible, state restored
- [ ] Every text field: type + inputmode + enterkeyhint + autocomplete
- [ ] Targets ≥44×44 pt / 48×48 dp with ~8 dp gaps; primary action in thumb zone
- [ ] Edge-to-edge padding: content clears status/nav bars; CTA above safe-area inset
- [ ] Back gesture works; no global back interception
- [ ] Offline queue + per-field conflict rules shipped (or explicitly out of scope)
- [ ] Notifications deep-link to a specific state
- [ ] Reduced-motion / Reduce Transparency / 200% text verified — nothing clips
- [ ] Foldable/window-class layouts: compact/medium/expanded at least sketched
- [ ] Kill-switch flag exists for the headline feature; physical-device pass done

## Metrics

| Metric | Target |
|---|---|
| Tab items | 3–5 |
| Touch target | 44×44 pt (iOS), 48×48 dp (Android), 8 dp apart |
| Reach zones | 7 mm center / 9 mm edge / 12 mm corner accuracy |
| Push opt-in | ~7.9% benchmark — beat with value-first, in-context prompts |
| Crash-free sessions | ≥99.5% |
| Gesture discoverability | coachmark → 80–90% usage |
| Feature reach | ≤3 taps; search past ~30 destinations |
| M3 Expressive lift | key elements spotted up to 4× faster |
| Cold start | <2 s perceived with skeleton/restore |

## Anti-patterns

- Gesture-only critical actions with no visible affordance.
- Permission prompts on first launch before any value.
- Pure-black (#000) dark themes with high-contrast text (halation).
- Silent sync conflicts that overwrite user work; device-clock LWW.
- Hard deletes offline (nothing left to tombstone); server-assigned IDs for offline creates.
- Store screenshots full of marketing copy instead of UI.
- Intercepting the system back gesture for non-essential reasons.
- Treating "works in simulator" as device-tested.

## Gotchas

- "Connected" event ≠ success — always retry with backoff + jitter against real responses.
- Pull sync must not overwrite rows with pending outbox entries — that's a conflict, not an update.
- Save cursor in the same transaction as the data, or a crash skips/duplicates changes.
- Android 16+ predictive back turns off if a callback grabs every back press.

## Deep reference (`docs/liquid-glass-design-guide.md`)

Search: `tab bar`, `app icon`, `inputmode`, `gesture`, `reduced-motion`, `dark mode`, `push`, `offline`, `foldable`, `widget`, `voice`, `upload`, `conflict`.
Blocks: Parts 432–441 (platform), 408–431 (mobile commerce), 294–371 (vertical flows), 476–487 (sync/ops).
