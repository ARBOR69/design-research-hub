---
name: app-development
description: "Load when building or reviewing native or cross-platform mobile apps — iOS 26/27 and Android 16 conventions, navigation, offline-first sync, push, gestures, foldables, or store submission. Use when the task mentions mobile, tab bars, predictive back, outbox sync, or app UX."
license: MIT
metadata:
  version: "3.6"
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

### Choosing a stack (Flutter vs React Native vs native)

1. **Default for a React shop: React Native + Expo.** RN's New Architecture (JSI + Fabric + TurboModules, default since 0.74/0.76) removed the JSON bridge; Expo Router v4 + EAS Build/Update give file-based nav and **OTA JS updates without store review**. ~85–92% iOS/Android code share.
2. **Flutter when UI is the product:** Impeller (default since 3.27) precompiles shaders — no first-frame jank. Benchmarks: cold start ~190–220 ms vs RN ~290–340 ms; complex animated lists 60 fps vs 52–58 fps; ~95–98% code share; official desktop/web from one codebase. Cost: Dart ramp, pub.dev plugins can lag Flutter releases, no true OTA.
3. **Native (Swift/Kotlin)** for games, AR/VR, or deep OS-level features (Live Activities, Siri Shortcuts) where every millisecond and API surface matters.
4. **Honest baseline:** for ~90% of apps (CRUD, forms, lists, navigation) both frameworks feel identical — choose on **team skills and hiring pool**, not benchmarks. Animation-heavy fintech charts and mid-range-Android cold start are where Flutter's gap becomes visible.
5. Deep native SDK needs (payments, maps, video, BLE/HealthKit) → check RN's ecosystem first; strict pixel parity across platforms → Flutter.

### Store submission & release gate

- Feature-flag rollout with tested kill-switch; canary first; never 0→100.
- Screenshots show the flow, not the device; privacy labels accurate; Accessibility Nutrition Labels only claim what *all common tasks* support.
- Physical-device pass with Larger Text 200% + Reduce Motion + Reduce Transparency ON; tablet/foldable emulator pass (Android 16 ignores orientation locks ≥600 dp).
- Verify per beta — shipped docs have contradicted behavior.

### Screen-reader accessibility pass (VoiceOver + TalkBack)

Context: WebAIM Screen Reader Survey #11 (2026) — **72.2% use VoiceOver on mobile, 29.5% TalkBack**; test both on **real phones** (conformance-grade = current OS + one previous; simulators are dev convenience only).

1. **Automated first, human for truth:** Xcode Accessibility Inspector (iOS) + Google Accessibility Scanner (Android) find missing labels, small targets, low contrast — they *cannot* tell whether a VoiceOver user can complete a purchase or whether swipe order makes sense.
2. **Walk five journeys with the screen dimmed** (tester relies only on what's spoken): register → primary transaction → settings → error recovery → back. Log per problem: platform, screen, steps, *what was heard*, *what was expected*; rank by journey completion — a journey that can't finish is a blocker.
3. **Per-screen audit:** meaningful name (not "button 4" or a filename) · reading order matches visual · focus lands where expected after screen changes and never sticks · roles/states announced (expanded/selected/on) · nothing depends on sight or gestures alone. 90-second structure audit: set TalkBack reading control to **Headings** — one h1, no skipped levels, outline alone should explain the page; then **Links** — every link must make sense out of context ("read more" ×N is the damning failure).
4. **WCAG 2.2 mobile criteria that bite:** 2.5.1 pinch/path gestures need single-pointer alternatives (with TalkBack on, your swipe handler never fires — TalkBack took the swipe) · 2.5.2 act on lift not touch-down · 2.5.7 dragging needs tap alternatives · 2.5.8 targets ≥24×24 CSS px (aim 44 pt/48 dp) · 1.3.4 both orientations · 1.4.4 text to 200% (system largest setting) · 1.4.10 no 2-D scrolling at 320 px.
5. **Dynamic changes must announce:** form errors on submit with TalkBack silent = 4.1.3 failure — render into `role="status"`/`aria-live="polite"` (or move focus to an error summary). Modal opens → focus moves in, stays in, returns to trigger on close.
6. **Fix with platform APIs:** iOS `accessibilityLabel` matching visible text + correct trait (hide duplicate visible labels); Android `android:labelFor`, `contentDescription` only when spoken ≠ visible, `importantForAccessibility`. Prefer native semantics over custom workarounds; **never claim a screen compliant from a code/screenshot audit — device run required.**

### E2E testing strategy (Maestro / Detox / CI)

1. **Hybrid pyramid:** emulators for unit + most UI tests on every PR · a small **real-device pool** for nightly E2E (manufacturer skins, low-memory kills, notches, OS quirks emulators can't show — keep the matrix small and representative: budget Android + flagship + 2 recent iOS) · cloud farm (Firebase Test Lab/BrowserStack) for release-candidate matrix runs.
2. **Tool choice:** **Maestro** (YAML, black-box via accessibility layer, any framework) — 10–15 min to first test, <1% flake, `runFlow` composition, Maestro Studio for locators; scales awkwardly past ~200 flows. **Detox** (RN-only, gray-box, JS-thread-aware) — 2–4 h setup, <2% flake when green, breaks loudly on RN/Xcode/Gradle bumps (budget a half-day per upgrade). **Appium** only for cross-platform scale or non-YAML needs. Many mature teams run **Maestro for smoke + Detox for deep** flows. Flutter: Maestro/Appium + `integration_test`; Detox doesn't apply.
3. **Cover 5–10 critical paths only** — signup, login, the money action, checkout/subscription, the one that would embarrass you in store review. Unit/component tests cover the rest; E2E for flows *you wrote tests for*, crash analytics for flows you didn't.
4. **Anti-flake rules:** assert on **testID/accessibility identifiers** (text locators break on first translation; adding the a11y id also helps screen-reader users) · condition-based waits, never `sleep()` · disable animations in test builds · per-test fixtures, no shared global account · **quarantine, don't delete** flaky tests — non-blocking job + time-in-quarantine tracked as tech debt.
5. **CI stages:** PR → lint/static + unit + component + instrumented on one emulator + debug build · merge → full instrumented matrix + E2E vs staging + internal track/TestFlight · nightly → full device matrix, perf benchmarks, security scans. iOS simulators need macOS runners (costlier) — run E2E on PRs touching critical paths, not every PR.

### Paywall & subscription engineering

1. **Store baseline (2026):** StoreKit 2 is the iOS API (load `Product`, `purchase()`, entitlements from `Transaction`, server validation via App Store Server API — never client-side receipt trust; `SKPaymentQueue` = "no longer supported"). Play Billing Library **8+ required since Aug 31, 2026** (v9.1 adds Billing Choice APIs). Fees: Apple 30% / 15% (Small Business, year-one subs) / **EU IAP 26%, alt-pay 20%, link-out 15% since Oct 1, 2026** / US link-out 0% post-Epic injunction; Play subs 10% + 5% billing = 15%.
2. **Disclosure rules both stores enforce:** name, duration, what's provided, **full localized renewal price as the most prominent price element** (per-week equivalence subordinate), trial length + end price, sign-in/restore, terms + privacy links, easy cancel path (Play requires an accessible cancellation route). Load prices **from the store, never hardcode** (Play: in-app price must match the billing sheet). Write required strings as real localized text, not images/webviews. Rejection triggers: paywall behind server flag without Notes-for-Review (2.3.1), premium screenshots without purchase note (2.3.2), false-premium pretenses (3.1.2(a)); **toggle paywalls rejected on iOS since Jan 2026**.
3. **Paywall design:** hard (higher conversion, higher uninstall) vs soft (bigger freemium base, slower but higher-LTV conversion) — position at a **value-experienced moment**, never before the user has felt anything. **1–3 plans, one primary CTA** (decision paralysis past two choices); lead with annual, show total + monthly-equivalent together, one honest comparison only. Copy from **user's own words** (reviews, tickets, onboarding). Say what happens after the tap.
4. **Instrument & test:** watch conversion, trial-to-paid, refund, **revenue per install** together (conversion alone can hide a worse business). Test one *meaningful* hypothesis (plan count, period emphasis, trial presence, trigger) — not button color; run a **full behavioral cycle** (weekly = 7 d, annual = 14 d refunds) before calling winners; segment organic vs paid. Benchmarks: 2–5% free→paid consumer, 10–20% B2B; annual discount 30–40% vs monthly; trial = shortest window to repeatable value.
5. **Lifecycle:** server notifications (App Store Server Notifications v2 / Play RTDN) make billing state authoritative server-side; configure billing retry + grace periods and mirror entitlements; check status every launch; handle proration/crossgrades inside subscription groups; involuntary churn is a config problem, not a UX one.

### App Intents & system surfaces (iOS 26+)

App Intents are Swift-native (`struct X: AppIntent`) — no intent definition file, no SiriKit domains. One registration surfaces actions in **Shortcuts, Spotlight, Control Center, the Action Button, widgets, and Apple Intelligence's on-device reasoning**.

1. **Model three things:** `AppIntent` (the action + parameters) · `AppEntity` (stable typed nouns — note, vehicle; wire Shortcuts steps together, power Spotlight, let Apple Intelligence bind user phrases to typed params via `entities(matching:)`) · `AppEnum` (fixed parameter choices). `AppShortcutsProvider` registers canonical phrases — **up to 10 per app, pre-indexed at install; every phrase must contain `(.applicationName)`** (Siri's disambiguation token). `negativePhrases` prevents false activations; call `updateAppShortcutParameters()` when dynamic options change.
2. **Spotlight = free discoverability:** conform searchable entities to `IndexedEntity` with `@Property(indexingKey:)` (iOS 26) — the system semantic index matches **by meaning, not just text**; large/changing datasets use `EntityStringQuery` instead. Donate via `CSSearchableItem.associateAppEntity(_:)`; named `CSSearchableIndex` batches (`beginBatch/endBatch`) survive crashes; stale index = invisible content — reindex on schema changes.
3. **The traps:** identifiers and phrases are a **public contract** (saved shortcuts depend on them — adding is safe, renaming breaks) · `SnippetIntent.perform()` must be **side-effect-free** (system may re-run it) · `suggestedEntities()` or the Shortcuts picker shows nothing · omit missing entities instead of throwing · `typeDisplayRepresentation` required on every entity/enum · unstable `AppEnum` raw values persist badly (prefer String).
4. **Test ladder:** `AppIntentsTesting` framework runs intents/queries **out-of-process against the installed app** (no Siri) → Shortcuts app UI (parameter shape) → Spotlight (index/link correctness) → on-device. Debug live invocations with the **App Intents Console** (Xcode 26: View → Debug Area).
5. **Cross-app:** `Transferable` + `IntentValueRepresentation` exports entities to other apps (`IntentPerson` for contacts); `IntentValueQuery` resolves incoming content to existing entities.

### Flutter performance pass (2026)

Budget: **16.6 ms/frame @60fps (8.3 ms @120Hz)** split across two parallel threads — UI (build) and raster (paint); red bars in the performance overlay = dropped frames. **Profile mode only** (`flutter run --profile`) — debug builds are 3–5× slower and lie. Impeller (default since 3.27) pre-compiles shaders: if a frame drops today, it's your logic, not shader warm-up — SkSL `--cache-sksl` workarounds are dead.

1. **Rebuilds (the #1 cost):** `const` constructors everywhere (skips rebuild — a codebase-wide audit cut rebuilds ~35%) · `setState` localized to the smallest changing widget (high-up calls rebuild the whole subtree) · scope changing parts into their own StatefulWidget · `RepaintBoundary` around animated subtrees.
2. **Lists & images:** `ListView.builder` (virtualized) never plain `ListView` · `itemExtent` for fixed-height items (skips O(n) measurement — 2–3 ms/frame saved) · **decode at display size**: `cacheWidth/cacheHeight`/`ResizeImage` (4K image shown at 384×216: 330 KB vs ~48 MB decoded raw) · `cached_network_image` · fixed dimensions so layout doesn't wait.
3. **Main isolate is single-threaded:** `async/await` does NOT help CPU-bound work (still runs on the main isolate) → `Isolate.run()` one-liner or `compute()` (web-safe); long-lived isolate for repeated work. Watch the Memory tab "staircase" (GC up, never back to baseline = leak).
4. **Raster killers:** `saveLayer()` (offscreen buffer — hides behind `ShaderMask`/`ColorFilter`/overflow text) · avoid `Opacity` in animations (`AnimatedOpacity`/`FadeTransition`) · prefer `borderRadius` over clip in scrolling lists.
5. **Ship size:** AAB (`flutter build appbundle`, 30–50% smaller delivery) · `--split-debug-info --obfuscate` (archive the symbols file for crash de-obfuscation!) · icon tree-shaking automatic (dynamic-by-name icons escape it) · deferred components/ODR for rarely-used features · `flutter build --analyze-size` → DevTools treemap. Web: `--wasm` (skwasm ~1.1 MB vs CanvasKit 1.5 MB, needs COOP/COEP for threaded render; iOS browsers excluded).

### React Native New Architecture migration (mandatory era)

Timeline: 0.74 bridgeless default → 0.76 stable → **0.82 (Oct 2025) runs only New Arch — no opt-out** (`newArchEnabled=false`/`RCT_NEW_ARCH_ENABLED=0` ignored) → **0.85 (Apr 2026) removed the Bridge from the codebase entirely** — legacy modules are broken without interop. Expo: SDK 54 last disable-able, SDK 55+ (RN 0.83+) all-in; ~83% of SDK 54 EAS projects were on New Arch by Jan 2026. Legacy frozen since Jun 2025 (no features/bugfixes; all new React/RN features land New-Arch-only).

1. **What it is:** **Fabric** (C++ cross-platform renderer — immutable shadow tree, concurrent/interruptible renders, synchronous layout) · **JSI** (direct C++ object references — no JSON serialization, synchronous calls) · **TurboModules** (lazy-loaded, Codegen-typed native modules) · **Codegen** (TS/Flow spec → native interfaces, build-time not runtime).
2. **Migration path (if ≤0.81):** upgrade to **0.81/Expo 54** (last version allowing legacy, with migration warnings) → enable New Arch, verify, ship to beta → upgrade to 0.82+ (no fallback). **Audit every native dependency first**: reactnative.directory New-Arch badge + `npx expo-doctor` (excludes via `reactNativeDirectoryCheck` when you know better) — third-party native views are the failure source. Migrate **module by module** (one-pass migrations make regressions unattributable); test both platforms simultaneously (silent-on-one-platform issues surface on the other); typical moderate app = **2–4 weeks**.
3. **Behavior changes that bite:** `setNativeProps` **silently no-ops** (worst class — wrong, not crashing; use state-driven or Reanimated) · `onLayout` state updates are **batched** since 0.74 (unbatched code needs updater functions) · touch/gesture timing tightened (regression-test custom gesture logic) · Pressable stuck-input regressions on Android + event listeners outliving components in hidden Activities (manual cleanup) · interop layers keep old modules alive but lack custom Shadow Node/concurrent access — "for the foreseeable future," not permanent; migrate your own native code to get shared C++/sync calls/Codegen types.
4. **Expectations discipline:** enabling New Arch may **not** immediately improve perf (your serialization may not have been the bottleneck) — the real wins are capabilities: measure in `useLayoutEffect` (measurement + state in one commit — kills tooltip jump), Suspense, Transitions, automatic batching. Hermes V1 (0.82+, opt-in flag): faster bundle load/TTI/bytecode caching — gather production signal before defaulting.

### Material 3 Expressive adoption (2026 default for new Android apps)

M3E (May 2025 → Android 16/Wear OS 6; **Compose APIs stable in material3 1.5.0, Nov 18 2026**) replaces easing+duration with **spring physics**: stiffness (speed) × damping (bounce decay; 1.0 = none) × initial velocity. Two schemes: **expressive** (default — damping 0.6–0.8 spatial, visible overshoot; hero moments, navigation, key interactions) vs **standard** (damping 0.9, minimal bounce; utilitarian/dense). `MaterialTheme.motionScheme` reads it; `MaterialExpressiveTheme` switches.

1. **Two token families × three speeds (fast/default/slow):** **spatial** (position, size, rotation, shape — *allowed* to overshoot) vs **effects** (color, opacity, elevation — **critically damped, never bounce color/alpha**). Token values are **device-class dependent** (watch/phone/tablet) so "fast" feels right per device — reference tokens (`md.sys.motion.spring.fast.spatial`), never raw spring constants per component. Legacy easing tokens remain for platforms without springs. One scheme for the product; override per screen/element only to emphasize key moments.
2. **Shape & emphasis:** 35 new MaterialShapes (cookie/flower/scallop) for avatars/loading/decorative emphasis — **never for tap targets whose bounds users must predict** · shape morphing rides spatial springs (square→circle selection) · **emphasis maps to importance**: one hero button per screen (two 96 dp buttons compete), expressive treatment = the most important action only. Pair morphs with a **color change or check icon** — a corner change alone is invisible to low-vision users.
3. **When to use which:** Expressive fully for consumer/media/social/Wear OS · **standard scheme + restrained shapes** for productivity, enterprise, finance, dense data UI (components still apply, dial emphasis down).
4. **Adoption checklist:** docked toolbars over bottom app bars; FAB menu over speed-dial · adopt spring tokens, **delete hardcoded durations/easings** · remap corner radii to the new scale · dynamic color with brand-seeded fallback, test all three contrast levels (e.g. expressive tone-30-on-tone-90 drops 13:1→7.2:1) · loading indicator for waits <5s (wavy progress on 300 ms reads as glitch) · **a11y:** `Role.RadioButton` + `Modifier.selectableGroup()` on custom radio groups (role without group = "radio button in a set that doesn't exist") · reduced motion = **no separate Android API** (only animation scale 0 / `areAnimatorsEnabled()`) — offer an in-app "Calmer motion" toggle that swaps to `MotionScheme.standard()`; audit springs→fades, morphs→crossfades. Watch the Reduce Blur accessibility setting (Color and Motion) — glass-heavy M3E UIs must survive it.

### App Store Optimization (ASO): search + convert

Two halves: **search visibility** (metadata + ratings) and **conversion** (icon, screenshots, preview, reviews) — both measurable, both testable. Apple's default product pages convert at **~1.6%** — your listing, not your ad budget, decides most organic installs. **Write each store separately**: the stores index different fields (copying one text into both underperforms both).

1. **Field matrix (verify current specs before export):** App Store — name 30 chars (**indexed, highest weight**), subtitle 30 (indexed), **keyword field 100 chars comma-separated, no spaces** (hidden; skip words already in name, skip plurals), description 4,000 (**NOT indexed — conversion only**: sharpest value prop in first 255 chars since most never tap "More"), promotional text 170 (no review needed — time-sensitive offers), metadata changes need a new version. Play — title 30 (indexed), short description 80 (indexed), long description 4,000 (**indexed: 2–3% primary-keyword density** in natural copy, stuffing = policy penalty), metadata updates anytime. Apple's **app tags** come from en_US metadata + AI + curation (you can only deselect), **screenshot captions are OCR-indexed since mid-2025** — 5–8 word captions carrying secondary keywords.
2. **Conversion hierarchy (from creative-testing data):** **icon > screenshots 1–2 > preview video > feature graphic (Play) > description copy** (copy iterations typically 2–8%). Icon = one bold shape readable at thumbnail (put it beside top-5 competitors before approving). Screenshot 1 shows the **outcome, not the login screen**; first 1–3 frames appear in search results — they must sell alone; one benefit per frame, caption legible on a phone. Preview: core action in first 3 seconds, sound off (previews autoplay muted). Feature graphic 1024×500 = billboard. Play needs ≥4 at 1080p for promotional surfaces; App Store allows 10 screenshots + 3 previews (≤30 s).
3. **Test & target:** Apple Product Page Optimization (up to 3 variants, graphics only, ≤90 d) · Play Store Listing Experiments (2 variants; or 5 localized simultaneously) — **one variable at a time**; reliability ≈400–500 conversions/variant at 95%; monthly screenshot tests for high traffic, 2–4 icon tests/year. **Custom product pages** (Apple up to **70**, since Jul 2025 they can rank organically for assigned keywords; Play custom listings up to 50) — match page to ad/keyword promise; Apple reports ~+2.5 pp conversion (156% over baseline) on referred CPP traffic. Track monthly: top 20–30 keyword ranks, search impressions, **page-view→install (target ≥30% organic; <20% = listing problem, <15% = serious)**, installs by source, D1/D7/D30 retention.
4. **Red flags (rejection/removal/quiet demotion):** keyword stuffing, competitor/trademark names, "#1"/price claims in title or icon, fake or incentivized reviews (Apple 3.2.2 bars forcing ratings), screenshots showing unbuilt features (2.3.1/2.3.3). **Localization ≠ translation**: re-run keyword research per market (literal subtitles lose the words locals actually type); tier markets (full 4–6 wk / selective 2–3 wk / translation only).

### Push notification permission strategy (the one-shot prompt)

**iOS gives you exactly one system prompt** — a denial is permanent unless the user finds Settings (almost nobody does). Android 13+ (POST_NOTIFICATIONS) mirrors this: off by default, **denied twice = dialog gone** (legacy ≤12 installs inflate aggregate opt-in to ~91%). Timing the ask is the difference between **30–45% and 55–70% opt-in** on the same cohort.

1. **The soft-ask pattern (single highest-impact technique):** show *your own* modal first — headline stating the benefit ("Never miss a price drop"), 2–3 concrete notification examples, a visual preview of the notification → "Enable" triggers the system prompt, **"Not now" preserves the system prompt for a later session** (don't burn it). Sequence: session 1 = deliver value, no ask · sessions 2–3 = contextual soft ask after first demonstrated value (first workout completed, order placed, message sent — emotional connection peaks) · declined → wait for a high-value trigger event. iOS **provisional authorization** (quiet Notification Center delivery with inline Keep/Off) converts 8–12% to full auth without spending the prompt.
2. **Governance — two distinct permissions:** the *system* permission to show notifications vs your own *marketing consent* (App Store 4.5.4: no promotional push without explicit in-app opt-in + in-app opt-out — store them separately). **Notification type taxonomy with caps:** transactional (no cap, one per event, users complain when missing) · user-requested alerts (once per event, explicit per-topic request) · reminders (rare, quiet hours 10pm–9am) · marketing (separate consent, off by default, start 2–3/week, tune by disable rate). Android channels map 1:1 to types — user disables promotions, keeps shipping.
3. **Format & targeting:** **rich notifications (image + 2–3 action buttons) = highest performers** (+22–56% opens over plain) · triggered/contextual sends **14.4% open vs 4.19% generic** (3–9× CTR) · segmentation +18–65% direct opens, personalization +37% — but median baseline is only **~3.1–3.4%** open; measure yours first. iOS summary scheduling deprioritizes to digest — use time-sensitive interruption levels only for genuine urgency.
4. **Instrument the funnel:** eligible → soft-ask impression → soft-ask CTA → system prompt shown → accepted → composite opt-in; segment by source/cohort/OS/app version; watch **permission regret** (immediate channel disables, in-app-never-interact, later revocation) and opt-in rate *by trigger event* to find which moments create durable subscribers. In-app messages to opted-out users lift their opt-in ~14%.

### Mobile CI/CD (build-time is the money bill)

**The expensive-runner paradox:** iOS runs on macOS runners (~10× Linux per minute) and historically took 2× the wall-clock of Android — the slowest build on the priciest machine. (Bitrise 2026: lines crossed — iOS avg 12.05 min vs Android 12.98, driven by M4 fleet + caching, not less work — iOS workflows run 10% *more* steps than a year ago.)

1. **The levers, measured:** **caching** = the dominant Android win (Gradle Build Cache adoption +53% YoY at ~35% hit rates; 25% off medians, 30% off slowest; EAS Gradle cache reports ~50% reductions — verify `FROM CACHE` in logs; keys from lockfile hash) · **iOS incremental** = restore DerivedData + dependency caches (30→15 min case studies; Xcode Build Cache since Q3 2025) · **split the monolith**: parallel iOS/Android lanes so failures don't cascade and retries don't re-run the other platform (queue −48%) · **offload device-farm UI tests** (18→9 min) · profile first — a real EAS trace showed **9.4 of 16.8 Gradle minutes = reanimated C++ × 4 ABIs** on the critical path (fix: ABI splits / ccache, not lint).
2. **Signing is the top transient failure:** provisioning/certificate/keychain flakes fail *late* — after the expensive compile — so re-kicks pay the full macOS bill again. Mitigations: lock-step around signing when lanes run parallel, dedicated keychain handling, treat clean-retry-cleared failures as infrastructure not code.
3. **Version pinning = reliability:** floating Xcode tags → **failure rate spikes +16 pp** for weeks after each major Xcode release; pin and upgrade on your schedule. Cache hygiene: nightly cleanup of artifacts >7 days (a case study held <500 GB NFS); watch cache hit rate on a dashboard (stabilized ~68% in one program) alongside per-stage durations.
4. **Structure the pipeline:** metrics per stage (Prometheus → Grafana: duration, cache hit, queue wait) · queue time counts (5.7 of 14.8 min iOS was macOS queue wait — plan capacity, not just compute) · AI-attributed builds: slightly *faster* and less failing in 19M-build data (10.7 vs 11.8 min) — but measured CI-side only; keep PR gates fast, expand nightly · test adoption metric: % workspaces actually executing tests (≥45% active).

### Deep links (Universal Links / App Links — verified or nothing)

Custom schemes (`myapp://`) are **dead for anything a user might click** (email/SMS/web): no web fallback, dead tap if uninstalled, chooser dialog without verification, scheme collisions. The verified HTTPS kind: iOS **Universal Links** (AASA file + Associated Domains entitlement) · Android **App Links** (`android:autoVerify="true"` + `assetlinks.json`) — OS-confirmed, opens silently, falls back to the browser when the app is missing.

1. **The association files — where 90% of failures live:** `/.well-known/apple-app-site-association` (**no extension**), `/.well-known/assetlinks.json` — **HTTPS, 200, `Content-Type: application/json`, and NO redirects** (Apple's fetch disables redirects; your CDN's apex↔www canonicalization silently kills it; Google's verifier same rule) · **exclude `/.well-known/` from SPA fallback rewrites** (serving index.html with a 200 passes naive reachability checks while handing Apple HTML) · **every host** in entitlements/manifest needs its own file (on Android ≤11 one broken host fails *all* hosts) · list **every signing fingerprint** — debug keystore, upload key, and Play App Signing's third cert (the one users actually run — the most common "links don't verify" cause) · relation string must be exact; appID = TeamID.bundleID.
2. **Caching reality:** iOS fetches AASA **through Apple's CDN** (within 24 h of install, ~weekly updates, **no invalidation API** — reinstall to refresh; iterate with `?mode=developer` on the entitlement, then delete+reinstall) · Android verifies at install/update (15+ re-verifies in background, edits take up to 7 days; force with `adb shell pm verify-app-links --re-verify`) · failed Android verification doesn't retry until reinstall/settings · entitlements are baked at signing — fixes need rebuild+reinstall, **ship association-file changes ≥1 week before the app update**.
3. **Test like a user:** typing a URL into the address bar **never** triggers universal links (direct navigation) — tap a real link in Notes/Messages · `xcrun simctl openurl`/`adb shell am start` bypass association (good for route testing, useless for verification) · iOS long-press → "Open in Safari" permanently routes that domain to Safari until reset via long-press → "Open in [App]" · email clients pre-fetch links: some Android clients open embedded webviews where App Links don't fire — workaround = redirect through your own `/l/xyz` page whose **button click is a real user gesture** · in-app browsers (Instagram/Facebook/TikTok) swallow links — need smart-link wrappers · validate in CI (`rndl validate`-style fingerprint assertions) before any signing change.
4. **Scope rules:** keep a custom scheme only for app-to-app handoffs/auth callbacks · intent URLs (Android) embed explicit web fallback for marketing links · audit legacy `Linking.openURL` calls when retrofitting; map routes (OS host/path → in-app route) and cover no-app, installed, and already-open states.

### Background work (WorkManager, quotas, foreground rules)

**Pick by who started it and how long it runs:** deferrable <10 min (sync, opportunistic uploads, periodic) → **WorkManager** (persists in Room across process death/reboots; picks JobScheduler/AlarmManager per API) · user-initiated transfer with visible progress (photo upload, file download) → **user-initiated data transfer job** (Android 14+) · genuinely long *user-visible* work (podcast, workout, navigation) → **foreground service with declared type** — the dividing line: *does the user expect ongoing progress in the notification shade?*

1. **WorkRequest mechanics:** constraints (network CONNECTED/UNMETERED/NOT_ROAMING, battery-not-low, charging, storage-not-low, idle) — **all must hold; unmet mid-run = stop + retry later** · `enqueueUniqueWork` policy: **KEEP** for uploads (duplicates waste bandwidth), **REPLACE** for syncs (latest wins) · chain `beginWith/then` for sequences · **periodic minimum = 15 min** (OS-enforced); use **flex windows** (6 h + 30 min flex = runs in that half-hour) so the system batches across apps · backoff: exponential (doubles from initial ≥10 s, cap 5 h) or linear; `setBackoffOnSystemInterruption` (2.11) applies backoff even when *system* stopped the work · combine similar tasks under one constraint set (one "sync everything" wake beats three) — but never a do-it-all mega-task.
2. **Expedited = quota, not a fast lane:** `setExpedited(OutOfQuotaPolicy.RUN_AS_NON_EXPEDITED_WORK_REQUEST)` for "within minutes" work (broadcast/exact-alarm/high-priority FCM responses) — runs immediately *if* quota allows; quota derives from **standby bucket + process importance** in a rolling window; exhausted → falls back (RUN_AS_NON…) or drops (DROP…) · only mark expedited when UX genuinely degrades otherwise (overrides system efficiencies = battery cost).
3. **Foreground service rules (target 34+/35):** every FGS needs `foregroundServiceType` · **dataSync total = 6 h/24 h across all your dataSync services** (timer resets on foreground; at limit → `onTimeout()` seconds to `stopSelf()` or fatal `RemoteServiceException`, further starts blocked) · `mediaProcessing` has its own 6 h budget · BOOT_COMPLETED can't launch dataSync/camera/mediaPlayback/mic/etc. · long uploads >10 min → worker `setForeground(ForegroundInfo(type=dataSync))` (counts against the 6 h budget; throws under restrictions) · `shortService` (<3 min) = escape hatch for "finish this one upload after backgrounding" · audit every `startForegroundService` call against a user action that justifies it — the fix is rarely try/catch-retry.
4. **Design & verify:** everything must survive **cancel-and-retry** (system will cancel freely) · `adb shell dumpsys activity services <pkg>` during migration — `fgRequired`/`fgServiceType` mismatches = crashes · iOS equivalent: BGTaskScheduler (BGAppRefreshTask/BGProcessingTask — no exact timing guarantee) + background URLSession for transfers; same principle: system owns the schedule, your job is idempotent resumable work.

### Crash & stability monitoring (release health is the gate)

Crash reporting (fatal grouping) ⊂ error tracking (fatal + non-fatal + performance). Free default: **Crashlytics** (unlimited, ANRs Android 11+, no OOM detection, no session replay) · **Sentry** when you need RN/KMP coverage, breadcrumbs→suspect commits→two-way Jira, session replay, OOM config · store-level truth: **Play Console Android Vitals** (no SDK, no breadcrumbs — but it decides store visibility).

1. **The numbers (and their traps):** **crash-free sessions** vs **crash-free users** — track both (session = code-quality/regression signal; user = real audience impact; power users open 50×/day → user rate runs lower) · benchmarks (Instabug 2025): top quartile **99.99%**, median **99.95%**, lagging 99.77% (iOS median 99.91 / Android 99.80) · **Google's store thresholds: user-perceived crash rate >1.09% overall or >8% on one model, ANR >0.47% or >8% one model (28-day window) = visibility/search penalty** · median ANR 2.62/10k sessions · **sort issues by affected users, not counts** (10k crashes from one restart-loop ≠ 10k users) · OOM is systematically undercounted (Jetsam/LMKD kill without crash traces; teams discover 60× more crashes once tracked — "app just vanished" = probably OOM).
2. **Pipeline hygiene:** **symbolication in CI, unattended** — dSYMs (Xcode run script), R8 mapping (`crashlytics:symbols:upload`), source maps (Sentry bundler plugin) — no symbols = no stacks; Play native debug symbols or native frames are bare · **ANR/OOM need explicit support** (hung apps throw no exception — Sentry "watchdog terminations", BugSnag OOM kills; ANR causes: main-thread disk I/O, sync network, heavy `onCreate`, lock contention → move to coroutines/DataStore/Room-suspend) · **configure alerts before shipping**: defaults often only regressed/trending — route new fatals/non-fatals/ANRs to Slack/PagerDuty you actually watch; velocity alert default = >1% sessions + 25 users/30 min (tune to drown less) · OEM fragmentation: same NPE stacks differently on Samsung/Xiaomi — expect manual merges at 50+ groups/release.
3. **Release health workflow:** per-release crash-free % + adoption on one dashboard (Sentry Release Health / Crashlytics Release) — **tie every alert to a build you can roll back**; suspect commit links the regression to the PR · compare new-vs-previous within hours of rollout · validate your SDK's reported crash-free against Vitals as ground truth (measured gaps: Sentry 0.1 pp, Crashlytics 0.2 pp; some APMs underreport on specific devices) · **SDK weight matters** (Sentry ~380 KB, Crashlytics ~290 KB, Datadog 1.7 MB).
4. **Choice shortcuts:** native iOS/Android on a budget → Crashlytics (free, but configure alerts + Jira is one-way) · React Native/KMP/multi-platform or need suspect commits/two-way Jira → Sentry · OOM/hang-first-class → Embrace/BugSnag · none covers WebSocket health/delivery-rate — custom telemetry if realtime is core.

### Mobile security hardening (server decides, client raises cost)

Four surfaces: **device** (secure storage, biometric step-up) · **network** (TLS, optional pinning) · **binary** (obfuscation, tamper checks) · **backend** (short-lived tokens, server-side authorization). **Every input from the app is hostile until revalidated server-side; every authz decision is server-side; anything in the IPA/APK is public.**

1. **Storage & secrets:** tokens/PII → EncryptedSharedPreferences/Keystore (**never** plaintext SharedPreferences; hardware-backed keys + `setUserAuthenticationRequired(true, 60)` ties decryption to a recent biometric) · never store raw passwords, non-revocable keys, or PII the server can return on demand — **what lives on the device should be revocable in one server call** · never log tokens, any build · no secrets in client code (Stripe/OpenAI/AWS keys belong behind your authenticated API) · strip console/debug tooling from release (`__DEV__`, Flipper, network inspection off).
2. **Transport:** cleartext denied by default since API 28 — an `http://` test endpoint left in prod is a compliance failure · TLS 1.2+/1.3, HSTS, forward secrecy · **pinning** for money/health/auth-value endpoints (consumer apps: enforced HTTPS + HSTS is often enough — the 2024 lesson: a bank *bricked* their app when an expired pin had no rotation plan): pin **SPKI of an intermediate, not the leaf** · **≥2 pins** (current + next-gen backup) · pins expire in-app *before* the server cert · **remote kill-switch** + failure telemetry (**never crash on pin failure** — log, alert, degrade) · never pin CDN/analytics domains (rotation = forced releases) · ship rotation via OTA updates (expo-updates) · Android: declarative `network_security_config.xml` `<pin-set>` or OkHttp `CertificatePinner`; iOS: `urlSession(_:didReceive:)`/TrustKit (report-only mode) · RN/Flutter: platform-native modules — JS-only pinning is bypassable.
3. **Integrity & anti-tamper (raise cost, don't promise invincibility):** **Play Integrity API** (replaced SafetyNet) — `appIntegrity`/`deviceIntegrity`/`appLicensingVerdict`, **validated server-side** (client checks patch out in minutes), fresh nonce per high-value action (<500 ms) · iOS DeviceCheck/App Attest · **R8/ProGuard minify+shrink+rename on every release** (R8 successor to ProGuard; strip logging) · Play App Signing split-key model (Google holds signing key, you hold upload key) · signature verification at startup (blocks repackaged APKs) · root/jailbreak detection = **multiple signals, warning not hard block** (false positives lock out paying users; ship as data/log/alert, blocking is a per-check policy decision; never crash — attackers iterate on your crash signal) · Frida/hooks defeat naive checks — layer signals, server-side scoring (5/6 clean → allow; 3+ dirty → step-up biometric), never one heuristic gating revenue · commercial RASP/DexGuard only for banking-grade threat models · MASVS framing: L1 baseline, L2 regulated, R anti-RE.
4. **Framework mapping:** MASVS eight control groups as the checklist spine · RN: `react-native-ssl-pinning` (public-key variant), jail-monkey signals, Terser/minification · always pair client signals with server enforcement — the client is advisory, the server is the control.

### Architecture (MVVM by default, MVI when state tangles)

**Layering first, pattern second.** Clean Architecture three layers: **domain** (pure — entities, use-cases; no framework deps = most testable) · **data** (repositories abstract local/remote sources; DTOs at the wire edge) · **presentation** (state holders + views). Dependencies point inward: presentation→domain, data→domain, domain→nothing. **Repository vs UseCase:** repository = *where data comes from*; use case = *one business operation* coordinating repositories (PlaceOrder composes 3 repos — that coordination belongs in neither ViewModel nor Repository).

1. **MVVM (default):** View observes a state holder; actions route back as method calls — natural fit for SwiftUI `@Observable` + Compose `StateFlow` · **the one-state rule borrows MVI's best idea:** each ViewModel exposes a **single immutable `uiState`** data class (`_uiState.update { it.copy(isLoading=false, items=result) }` = atomic updates, no ten-mutable-flags mess) · Google's strong recommendations: UDF, **no events *from* ViewModel to UI** (process immediately → state update; transient things like snackbars/navigation = state *or* consumed-event semantics — pick a rule, one-off events must not replay on config change) · no lifecycle refs in VMs (no Activity/Context/Resources) · screen-level VMs only (not per-widget) · coroutines/flows + `WhileSubscribed(5000)` · prefer **fakes over mocks**; test VMs + repositories + navigation + Macrobenchmark.
2. **MVI (reach for it when…):** screen has complex multi-dimensional state (search+filter+pagination+retries+offline) · event-driven/real-time flows · you want **deterministic state machines**: reducer is a pure `State + Intent → State` (time-travel debug, crash-state replay, "given start state + intent → expect next state + effects" tests) · intents = *any* input (taps, lifecycle, pushes, timers, refresh) · **side effects must be visible/testable — never hidden in rendering** (Effect layer or orchestrated effects) · cost: medium boilerplate (Intent/State/Effect/Reducer per screen) — **MVVM wins most screens; MVI when MVVM produces tangled state logic** (checkouts, trading tickets, multi-stage flows) · TCA on iOS = MVI-grade test-store assertions, steeper learning curve.
3. **Migration & scale:** incremental UDF adoption on existing MVVM: gather per-screen state into one sealed/data class → replace `var isLoading` with immutable StateFlow → add intent-style functions instead of scattered mutations → promote state up to VM (Compose conventions) · **modularize by feature once ~25+ screens or a second squad** (folder-split monolith is fine for a 6-week MVP) · ViewModel = state+behaviour provider, **not coordinator** — navigation lives in a separate router/coordinator (the "second controller" failure), heavy mapping lives in domain/UI-model layer · common mistake: ViewModel as god-object orchestrating flows + navigation + mapping = the MVC it replaced.
4. **Platform mapping:** Android = AAC ViewModel + StateFlow + recommendations above · iOS = SwiftUI views + `@Observable` VMs (+Coordinator for nav) · RN = Zustand/Redux + feature folders · Flutter = Bloc/Riverpod · pick per-screen: MVVM → MVI/TCA → transactional outbox for offline, in that order of ceremony.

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

## Resources

- Apple Human Interface Guidelines: https://developer.apple.com/design/human-interface-guidelines
- Material 3 (Expressive): https://m3.material.io · Android 16 behavior changes: https://developer.android.com/about/versions/16/behavior-changes-16
- Predictive back / edge-to-edge: https://developer.android.com/guide/topics/ui/navigation/predictive-back-gestures
- Expo (Router, EAS Build/Update): https://docs.expo.dev · React Native New Architecture: https://react.dev/blog/2024/10/07/react-native-new-architecture
- Flutter (Impeller, performance): https://docs.flutter.dev/perf · Dart: https://dart.dev
- Offline-first patterns: Android guide https://developer.android.com/topic/architecture/data-layer/offline-first
- WebAIM Screen Reader Survey #11 (2026): https://webaim.org/projects/screenreadersurvey11/
- Apple VoiceOver practice: https://support.apple.com/guide/voiceover/turn-on-and-off-voiceover-vo36775/ios · Xcode Accessibility Inspector
- Google TalkBack + testing guide: https://support.google.com/accessibility/android/answer/6151827 · Accessibility Scanner: https://support.google.com/accessibility/android/answer/9325012
- BBC AT testing guide (minimum combinations): https://www.bbc.co.uk/accessibility/forproducts/guides/mobile-and-tablet/
- Maestro: https://maestro.mobile.dev · Detox (Wix): https://wix.github.io/Detox/ · Firebase Test Lab: https://firebase.google.com/docs/test-lab
- Appium: https://appium.io · XCUITest/Espresso native runners (platform docs)
- StoreKit 2: https://developer.apple.com/documentation/storekit/in-app_purchase · App Store Review Guidelines 3.1: https://developer.apple.com/app-store/review/guidelines/
- Play Billing Library: https://developer.android.com/google/play/billing · Play Subscriptions policy: https://play.google.com/about/monetization-ads/subscriptions/
- RevenueCat (paywall analytics): https://www.revenuecat.com
- App Intents: https://developer.apple.com/documentation/appintents · WWDC26 App Schemas: https://developer.apple.com/videos/play/wwdc2026/240/
- Flutter performance: https://docs.flutter.dev/perf/ui · DevTools: https://docs.flutter.dev/tools/devtools · Impeller: https://docs.flutter.dev/perf/impeller
- React Native New Architecture: https://reactnative.dev/architecture/overview · Library compatibility: https://reactnative.directory · Expo New Arch: https://docs.expo.dev/versions/latest/expo/next/
- Material 3 Expressive motion: https://m3.material.io/styles/motion/overview/how-it-works · M3 in Compose: https://developer.android.com/develop/ui/compose/designsystems/material3 · Android haptics: https://developer.android.com/develop/ui/views/haptics/haptics-principles
- App Store Connect / Product Page Optimization: https://developer.apple.com/app-store/product-page-optimization/ · Play Console experiments: https://support.google.com/googleplay/android-developer/answer/6329123
- UNUserNotificationCenter: https://developer.apple.com/documentation/usernotifications/asking-permission-to-use-notifications · POST_NOTIFICATIONS: https://developer.android.com/develop/ui/views/notifications/notification-permission
- Gradle build cache: https://docs.gradle.org/current/userguide/build_cache.html · fastlane: https://docs.fastlane.tools · EAS build caching: https://expo.dev/changelog
- iOS AASA: https://developer.apple.com/documentation/supporting-associated-domains-in-your-app · Android App Links: https://developer.android.com/training/app-links
- WorkManager: https://developer.android.com/develop/background-work/background-tasks/persistent · FGS types: https://developer.android.com/develop/background-work/services/fgs
- Android Vitals thresholds: https://support.google.com/googleplay/android-developer/answer/9859455 · Sentry mobile: https://docs.sentry.io/product/issues/
- Play Integrity API: https://developer.android.com/google/play/integrity · OWASP MASVS: https://owasp.org/www-project-mobile-app-security/
- Android architecture: https://developer.android.com/topic/architecture · Clean Architecture: https://blog.cleancoder.com/uncle-bob/2012/08/13/the-clean-architecture.html

## Deep reference (`docs/liquid-glass-design-guide.md`)

Search: `tab bar`, `app icon`, `inputmode`, `gesture`, `reduced-motion`, `dark mode`, `push`, `offline`, `foldable`, `widget`, `voice`, `upload`, `conflict`.
Blocks: Parts 432–441 (platform), 408–431 (mobile commerce), 294–371 (vertical flows), 476–487 (sync/ops).
