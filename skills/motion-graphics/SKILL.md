---
name: motion-graphics
description: "Load when designing or implementing motion — timing, easing curves, After Effects graph-editor workflow, web animation choice (CSS vs GSAP vs WAAPI), scroll-driven animation, or reduced-motion handling. Use when the task mentions easing, keyframes, animation, parallax, or motion specs."
license: MIT
metadata:
  version: "3.9"
  corpus: "liquid-glass-design-guide Parts 1-140, 372-441"
---

# Motion Graphics Skill

Distilled from the Liquid Glass corpus + dedicated easing/motion research (2026). Deep-reference the map at the end.

## Principles

1. **Timing and spacing are the grammar.** Timing = frames a move takes; spacing = where in-betweens sit. Ease-in-out (spaced at both ends) reads natural; ease-out (bunched at arrival) reads snappy for UI entrances; linear only where constant speed is correct (tickers, unknown-duration progress).
2. **Easing is a curve, not a label.** In After Effects, each keyframe stores incoming/outgoing **speed** (units/second, 0 = at rest) and **influence** (% of reach toward the neighbor). Easy Ease (**F9**) sets the default **33.33%** both sides — a starting point, not a finish. Exact values: **Animation → Keyframe Velocity (⌘/Ctrl+Shift+K)**. For snappy UI arrivals, push the final keyframe's *incoming* influence to **70–90%** (70–75% is the classic settle); for exits, mirror it — long handle on the *first* keyframe so the object builds speed and leaves. Standard CSS ease-in-out ≈ `cubic-bezier(.42,0,.58,1)`.
3. **One move, one job.** Composite (position + scale + opacity) only for one logical gesture; otherwise stagger 30–60 ms with an ease-out ramp. Overshoot = keyframe slightly past target, keyframe back a few frames later, ease both — for scale pops and bouncy text, never destructive/blocking actions.
4. **Duration budgets:** micro-interactions 150–250 ms; layout/page transitions 250–450 ms; >500 ms needs progress feedback; <100 ms reads instant; >300 ms reads sluggish for taps. Stagger steps ≤60 ms so the group still reads as one action.
5. **Graph-editor craft (AE):** keyframes say *what*; the graph says *how*. **Speed graph** (default for Position) shows acceleration — steep = fast, flat = still; **value graph** for opacity/rotation/scale (separate dimensions on Position first, or you can't shape X/Y independently). Recipe: F9 → Shift+F3 → Edit Speed Graph → drag the end keyframe's handle left until the peak shifts toward the start (brisk exit, gentle settle). Hold keyframes (Ctrl/Alt+H) for stepped/stop-motion/glitch. Alt/Option-drag splits incoming/outgoing handles. Useful expressions: `time`, `wiggle(freq,amt)`, `loopOut("cycle")`, `linear()`. Shortcuts: U/UU reveal keyframes, J/K jump between them, P/R/S/T/A single properties.
6. **Physicality beats decoration:** springs for direct manipulation; motion must explain *what changed and where it went*. NN/g on iOS 26: "Motion for motion's sake is not usability."
7. **Choose the web runtime by class, not habit:**
   - **Decorative** (hover, fade-ins, scroll reveals without callbacks) → **CSS/WAAPI: 0 KB, compositor-thread, 0 ms main-thread**. CSS scroll-driven animations (`animation-timeline: scroll()/view()`, Baseline Oct 2026) replace Intersection-Observer parallax/progress patterns — measured 0 ms scroll scripting vs GSAP ScrollTrigger's ~2–4.2 ms (spikes ~11 ms) per scroll event; one migration cut p75 INP 224→104 ms and 47→16 KB critical JS.
   - **Functional/sequenced** (pinning, scrub with callbacks, cross-element timelines, physics, runtime pause/reverse) → **GSAP** (~27 KB gz core+ScrollTrigger; free under GreenSock license since Apr 30, 2025). **Framer Motion** 34–46 KB with +30–70 ms INP per active animation — tree-shake and lazy-load; one editorial site cut p75 INP 268→152 ms by moving decorative motion from Framer to CSS.
   - **Page-to-page morphs** → View Transitions API (same-document is Baseline; cross-document not yet everywhere).
   - Classify every animation, measure with **LoAF + CrUX** (not Lighthouse lab): LoAF names the scripts blowing >50 ms frames; pure compositor animations produce zero LoAF entries.
8. **Reduced motion is a design variant:** keep state change, drop travel — fade/opacity-only, no parallax, no autoplay loops. `reduce ≠ none`.
9. **Motion tokens:** durations × easings × distances as tokens — "no duration or easing literal anywhere in the application" is a checkable rule. A card spring and a menu spring must share physics.
10. **Export hygiene:** animate `transform`/`opacity` only (16.6 ms budget at 60 fps); `will-change` sparingly; **.mogrt** packages lock version/fonts/expressions — *only* properties dragged into the Essential Graphics panel are editable downstream, which is exactly the point (keyframes, curves, travel stay locked). `.ffx` presets can break on legacy expression syntax — re-save against your current version.

## Workflows

### UI micro-interaction
1. Name trigger + state change (what does the user learn?).
2. Duration band (150/250/400) + easing role (enter=ease-out, exit=ease-in, emphasis=ease-in-out).
3. Reduced-motion variant first, not after.
4. Prototype at real 60 fps; scrub the recording.
5. Tokenize into the motion scale; reuse.

### After Effects → production
1. Named layers; pre-compose groups before group-wide effects; nulls as controllers; adjustment layers for shared grading.
2. Keyframe Position/Scale → F9 → speed-graph pass (70–75% incoming influence on settles; mirror for exits).
3. Check frame count × duration against the band; kill off-budget moves.
4. Reveal all keyframes (U/UU) for a sanity sweep; check expressions for errors (UU).
5. Handoff: .mogrt (locked essentials) or Lottie/webm-alpha; motion spec = trigger, curve, duration, reduced variant.

### Web motion decision
Scroll-linked decorative? → CSS `view()/scroll()` first (progressive enhancement — Safari 26+ / Chrome 115+ / Firefox 159+; guard older). Needs pin/callback/scrub/sequence? → GSAP, lazy-loaded. Morph between routes? → View Transitions. Then verify on a mid-tier phone with LoAF clean.

### Choosing a delivery format (Lottie vs Rive vs code)

Ask one question: **does the animation need to know something the designer didn't know at export time?**

- **No** (onboarding illustration, empty state, marketing loop, splash) → **Lottie**, every time. Prefer **`.lottie` (dotLottie)**: ZIP container, **50–80% smaller** than `.json`, multi-animation containers with shared assets, theming/slots. Use `@lottiefiles/dotlottie-react` — the old `react-lottie-player` is **deprecated**. dotlottie-web now renders on **GPU (WebGL/WebGPU via ThorVG)** — feature-detect WebGPU, fall back to WebGL, software last; dynamic-import the WASM out of the main chunk.
- **Yes** (pointer-follow, interruptible, data-driven counts, error states) → a format that stores **rules**: **Rive** state machines (~140–200 KB WASM, 118 fps at 50 instances vs Lottie's 42), or code (CSS/GSAP). A Lottie "interactive" held together by 150–400 lines of frame-range glue is the signal to switch.
- **CSS/SVG** for anything compositor-friendly: 0 KB, 120 fps at 50 instances, native a11y — Lottie's SVG renderer interpolates paths on the CPU; 20+ instances cause GC pauses.

**Lottie authoring rules:** semantic layer names (`astronaut-body`, not `Shape 12` — unreadable JSON kills color theming); 30 fps for UI, trim empty head/tail frames; composition ≈ final screen size; run the **Feature Checker** before export (3D layers, standalone Gaussian blur, some blend modes, external-dependency expressions don't survive); optimize `.json` → `.lottie` (20–40% extra win); `useSubFrames={false}` when a 30 fps animation runs on a 60 Hz screen.

### View Transitions implementation (2026 status)

- **Same-document (SPA)** — `document.startViewTransition({ update })`: **Baseline Newly Available since Oct 14, 2025** (Chrome 111 / Safari 18 / Firefox 144). Safe to ship. Style via `::view-transition-old(root)` / `::view-transition-new(root)`; shared elements need the **same unique `view-transition-name`** on both sides (duplicates = transition skipped); `view-transition-name: match-element` auto-names list items; `view-transition-class` lets many elements share one animation; `types: ["backward"]` branches direction; promises: `ready` / `updateCallbackDone` / `finished`; skipped when page visibility is hidden.
- **Cross-document (MPA)** — no JS trigger; both pages opt in with `@view-transition { navigation: auto; }` (must be in **outgoing and incoming** CSS). **Not Baseline** (MDN: limited availability — no stable Firefox until v162, ~Dec 8, 2026; still treat as progressive enhancement). Constraints: same-origin, user-initiated (link clicks + back/forward fire it; address bar/bookmarks/reload don't), **4-second timeout** (slow TTFB kills it silently), images distort by default → `::view-transition-old(hero), ::view-transition-new(hero) { object-fit: cover; }`. Lifecycle: `pageswap` (outgoing) / `pagereveal` (incoming) — guard `if (!event.viewTransition)`, use to assign names/types just-in-time; `:active-view-transition` (Baseline Jan 13, 2026) suppresses sticky toolbars/focus rings mid-transition; `:active-view-transition-type()` branches forward/back styling.
- **Reduced motion is mandatory:** gate the opt-in — `@media (prefers-reduced-motion: no-preference) { @view-transition { navigation: auto; } }`.
- **Decision:** SPA morphs → same-document VT (Baseline, default choice for detail/list transitions). MPA polish → cross-document VT as enhancement with a working non-animated path. Scroll choreography stays with scroll-driven CSS; pin/callback timelines stay GSAP.

### Spring physics & the motion vocabulary

1. **Tween (duration) vs spring (physics):** a duration is a function of the *clock* — interrupting it snaps. A spring is a function of *position + velocity* — it picks up the new target from where it actually is, no jump. **Springs for anything position/scale, gesture-driven, or interruptible** (drag, swipe-away, cursor follow, layout shifts); tweens/ease curves fine for simple enter/exit of detached elements (dropdown fades).
2. **Parameter recipes** (Motion/Framer notation — package renamed to `motion`, `framer-motion` still re-exports):
   - `{ stiffness: 300, damping: 30 }` — **reach**: snappy, settled. Buttons, toggles, small reveals (default start: 260/20).
   - `{ stiffness: 180, damping: 24 }` — **reveal**: softer. Modal entries, drawers.
   - `{ stiffness: 120, damping: 20, mass: 1.2 }` — **weight**: heavy objects, cards thrown, drag.
   - `{ stiffness: 500, damping: 35 }` — **micro**: cursor follows, hover micro-feedback.
   - Rules: high stiffness+high damping → snappy/no bounce · low+low → slow/bouncy · mass = inertia (bump to 1.2–1.5 for sidebars/banners) · bounce 0.1–0.2 soft-lands most UI · `bounce: 0` for precision selections · **stiffness >700 risks micro-stutter** (spring settles faster than low-Hz displays render).
3. **Tokenize the vocabulary** — export `{ reach, reveal, weight, micro }` as named transitions; changing "reach" updates every button at once. Default spring (100/10) is too bouncy for UI — don't ship it raw.
4. **Mechanics:** `AnimatePresence` wraps conditionals/list exits (`mode="wait"` for tab swaps); `layout` animates layout shifts safely; **`layoutId`** shared between two elements = the one-line hero morph (list item → lightbox); variants + `staggerChildren: 0.08` for groups; `whileHover`/`whileTap` micro-feedback.
5. **What never animates:** width/height/padding/margin (layout thrash — use `scaleX/scaleY` or `layout`) · error/validation motion (makes failures feel unserious) · long-form body content (default = *appear*; animate what's around it) · laggy cursor followers (worse than none).
6. Package weight reality: framer-motion ~106 KB min / ~34 KB gz — tree-shake via **LazyMotion + `m` component**; still a main-thread cost vs CSS (see runtime table above) — decorative-only motion belongs in CSS.

### The 12 principles, mapped to UI

Disney's Thomas & Johnston catalog — the heavy hitters for interfaces are **easing, timing, follow-through/overlap, anticipation**; keep *all* of them subtle (2–5% max on deformation) or it turns cartoonish.

| Principle | Web implementation |
|---|---|
| Squash & stretch | Press `scale(0.97, 1.03)` → release; **volume constant** (Y −5% ⇒ X +5%) |
| Anticipation | Micro-back-move before the action: dropdown shrinks 2–3% first; button dips 50–100 ms before springing — save for delete/heavy actions or it's a gimmick |
| Staging | One primary animation at a time; backdrop fades → panel slides → control highlights; dim background during modal focus |
| Straight-ahead vs pose-to-pose | UI is pose-to-pose by nature (we define states, browser fills frames) — CSS keyframes for repeatable, JS/physics for organic |
| Follow-through / overlap | Children settle *after* the parent stops: `animation-delay` decreasing stagger 30–60 ms; kills the robotic lockstep |
| Slow-in/slow-out | Never linear for UI: enter `cubic-bezier(0,0,.2,1)`, exit `cubic-bezier(.4,0,1,1)`, standard `(.4,0,.2,1)` |
| Arcs | Real motion curves — `offset-path` or combined X/Y with different easings instead of ruler-straight translates |
| Secondary action | Supports, never competes: shadow grows on hover, icon rotates while button scales, quiet toggle click |
| Timing | Micro 100–200 ms · transitions 200–400 ms · sequences 400–700 ms — same action = same duration everywhere |
| Exaggeration | Noticeable, not jarring: hover scale 1.05–1.01, error shake 10–20 px (nobody misses it) |
| Solid drawing (solid design) | Consistent `transform-origin`, `perspective` for 3D, transforms that don't contradict |
| Appeal | Purposeful motion at 60 fps; custom easing as personality; clarity > cuteness |

### Scroll-driven animations (CSS `animation-timeline`) — Baseline since 27 Oct 2026

Bind an animation's progress to **scroll position instead of the clock**: keyframes as usual, then `animation-timeline: scroll(root block)` (scroll progress) or `view()` (an element's journey through the scrollport — named ranges `entry`/`exit`/`contain`/`cover`). The browser computes progress on the **compositor** — no scroll listener, no per-frame JS, keeps 60fps while the main thread is busy. Support: Chrome/Edge 115+, Safari 26, **Firefox 159 (Oct 27, 2026 — now Baseline newly available)**.

1. **Declaration order is a silent killer:** the `animation` shorthand *resets* `animation-timeline` to `auto` — always declare `animation-timeline`/`animation-range` **after** the shorthand (and it can't be set *by* the shorthand in FF/Safari at all). Duration is meaningless on a scroll timeline but must be **non-zero** (convention: `1ms`; `0s` makes some engines skip it).
2. **Gotchas:** `overflow: hidden` creates a scroll container — `scroll(nearest)` finds the wrong element (use `clip` for cosmetic clipping) · named timelines are visible only to defining element + descendants — hoist with `timeline-scope` on a shared ancestor · `animation-range: 0 200px` caps an effect so the header doesn't animate the whole page · no `from` keyframe needed — the element's current style is 0%.
3. **Choose the driver:** scrubbed effects (progress bar, parallax, shrink-on-scroll) → scroll timelines; **trigger-once reveals → IntersectionObserver** (scroll position ties state to position — back-scroll rewinds, stop-halfway stays half) — this is a feature for scrubbing, a bug for reveals.
4. **Guardrails:** feature-detect (`CSS.supports('animation-timeline: scroll()')` / `@supports`) with a static-or-listener fallback — the Chrome-team polyfill runs main-thread and loses the perf win; **`prefers-reduced-motion`**: disable/soften (a progress bar that doesn't move is fine — content moving isn't); never hide content behind an animation that might not run (unanimated state must be usable — WCAG 2.3.3 treats scroll as an interaction); animate **transform/opacity** only (width/padding/shadow = main-thread every frame — `scaleX` for bars, not `width`); no blanket `will-change` (memory), it's auto-promoted for these anyway.

### Loading states: skeleton vs spinner (the honest evidence)

The skeleton's origin is Luke Wroblewski's 2013 "Avoid The Spinner" — and the strongest claims still trace to blog posts, not settled science. **Viget 2017 (n=136): skeleton lost to spinner and blank** (perceived wait 2.82 s vs 2.41 s; "loaded quickly" 59% vs 74%) — while Chung's mobile studies (n=80+80) and a 41k-session dashboard A/B (skeleton cohort returned **24% more**) found skeletons ahead. The synthesis: **context > pattern** — familiar layouts, short waits, progressive filling favor skeletons; unfamiliar UI and longer waits favor plain indicators.

1. **Wait bands (Nielsen's 0.1/1/10 s mapped to loading UI):** <~300–500 ms → **show nothing** (a spinner flashing for 150 ms reads as a glitch — worse than no indicator) · ~1–10 s → skeleton for **content-shaped, predictable** layouts (tables/cards/charts), spinner for actions/unfamiliar screens · >10 s → determinate progress + what's happening + cancel — a skeleton past 10 s communicates zero progress and reads as hung.
2. **Skeleton rules if you use one:** match the **real geometry exactly** (160 px block replaced by 200 px image = 40 px CLS — you've paid for the shift *and* drawn attention to the wait) · **fill progressively** (header → images → text reads as progress; one static shimmer that swaps at once is "a spinner with better posture") · wave/shimmer **left-to-right, slow and steady** beats pulsing (perceived shorter in every comparison) · resolve to content immediately per region — never let it shimmer past failure (error state must replace it) · `prefers-reduced-motion`: static grey block loses nothing (the animation isn't buying perceived speed anyway) · grey rectangles are invisible to screen readers — mark the region busy with a live label.
3. **The real argument for skeletons is structural, not psychological:** they reserve layout (CLS 0.1 target, p75) and bound the uncertainty ("the table is loading, here is where it will be") — Kahneman's loss aversion: an open-ended wait is a continuous loss; the skeleton converts it to a bounded one.
4. **Skeletons only exist for post-initial content** (AJAX grids, filtered lists, infinite scroll, dynamic tabs, API panels) — server-rendered pages with content in HTML have no skeleton phase.

### Entry/exit animations from `display: none` (@starting-style + allow-discrete)

CSS transitions don't fire on a first style update or a `display: none → visible` change — dialogs/popovers/appended nodes just *appear*. Two Baseline-2024 features (Chrome 117 / Firefox 129 / Safari 17.5, ~91%) fix it; three states manage the lifecycle: **starting style** (entry frame only), **open style**, **closed style**.

1. **The recipe (dialog example):** open state `dialog[open] { opacity: 1; translate: 0 0 }` · `@starting-style { dialog[open] { opacity: 0; translate: 0 -30% } }` (the "before open" frame — entry only; exit transitions back to the *default closed* style, never back to starting-style) · closed state with `transition: opacity .4s, translate .4s, display .4s allow-discrete, overlay .4s allow-discrete`. `allow-discrete` flips discrete values: **display goes none→visible at 0%, visible→none at 100%** (element stays on screen for the full exit) — without it, display flips instantly and the exit exists only on paper.
2. **Order & structure rules:** `@starting-style` must come **after** the open-state rule (same specificity — placed before, it's silently ignored) · put `allow-discrete` **per-property in the shorthand** (`transition: …, display .4s allow-discrete`) or `transition-behavior` *after* the shorthand (before it = ignored) · `::backdrop` needs a **standalone** `@starting-style` block (nesting doesn't work for pseudo-elements) · MDN's cross-browser safety: declare the transition twice — once plain, once with allow-discrete.
3. **The top-layer gap:** `overlay` (browser-set, unstyleable) tells the engine "don't remove from top layer until the transition ends" — **Chromium-only**; elsewhere the dialog vanishes from the top layer at close: backdrop disappears, page content paints over the fading panel (one-frame flicker, near-impossible to debug if unknown). Firefox display transitions still behind a pref (a re-declared `transition-behavior` support regression was noted Oct 2026) — Firefox exits may be instant while entries animate. **`@supports` can't detect the real behavior** (it returns true even where exits fail) — if the exit fade matters, plan `Element.animate()` while still open, *then* `hidePopover()`/`close()` (a CSS-class trigger proved unreliable on Esc in WebKit).
4. **Progressive enhancement + a11y:** the plain (no-allow-discrete) transition already gives opacity/translate everywhere — discrete properties are the bonus · `prefers-reduced-motion: reduce` → `transition: none` on popover/dialog/backdrop **and** empty the `@starting-style` overrides so elements appear in final state.

### Haptics as a feedback channel (beyond the visual)

Haptics are a **third feedback channel** — Apple HIG and Android's haptics principles converge on the same doctrine: they must reinforce a **causal relationship** with the action that caused them, or they read as gratuitous.

1. **Platform contracts:** iOS — use **system patterns for their documented meanings** (notification/impact/selection categories via `UIFeedbackGenerator`; don't repurpose a documented pattern — make a generic/custom one instead); standard components (toggles, sliders, pickers) already play system haptics. Android — prefer **action-oriented `HapticFeedbackConstants`** over raw one-shot vibrations (`createOneShot`/`vibrate(long)` are legacy): the platform guarantees consistency across devices *and provides fallbacks* — that's an accessibility argument, not just polish. Rich haptics = sequenced clear primitives (varied amplitudes/intervals) when the plain feel gets monotone.
2. **The design rules:** **match intensity/sharpness to the accompanying animation** (visual + tactile + audio in harmony — sync sound with haptics; an out-of-sync haptic feels like broken hardware) · **short haptics for discrete events** (long-running haptics dilute meaning and distract — long vibes also startle and buzz audibly; ease-in the amplitude ramp on any long vibration) · **frequency discipline**: the "just right" occasional haptic becomes tiresome frequent — selection `click` overused = confusing overlapping clicks; very frequent events (scrolling, text-handle drag) = **very subtle**, ramp amplitude as you approach a target (drag/snap) · **consistency**: same effect for all similar interactions (form submit = same haptic everywhere) so users learn the vocabulary · make haptics **optional/mutable** and ensure the app is fully enjoyable without them · check side effects (vibration vs camera/gyro/mic).
3. **Custom patterns (Core Haptics / VibrationEffect.Composition):** control **sharpness** (soft/rounded/organic ↔ crisp/precise/mechanical) and **intensity**; transient + continuous events combine; audio-coupled haptics (Android `HapticGenerator`, OGG haptic channels) deliver rhythm — **without a sense of rhythm, repeated haptics read as random buzzes people learn to ignore**.
4. **Test on hardware only** (simulators don't vibrate; check ringer/silent switch on iOS; older devices lack the Taptic Engine) · keyclick target ≈ 10–20 ms input (actuator rings on ~20–50 ms more) · co-design visual + audio + haptic effects as one pass, not three afterthoughts.

### Shared element transitions (native: Compose & SwiftUI)

The native analogue of CSS View Transitions — one logical element morphs across a screen swap instead of fade-out/fade-in.

1. **Compose (stable, Android):** `SharedTransitionLayout` (outer container — must wrap **both** children of the screen-swapping `AnimatedContent`/NavHost, or the scopes never meet) + `Modifier.sharedElement(sharedContentState, animatedVisibilityScope)` / `sharedBounds(...)`. **The key is the whole contract:** stable, content-based (`"card-${id}"`, not index, never a value that regenerates per recomposition), **unique per visible transition** — two visible elements with one key = the coordinator picks arbitrarily. Nav3 exposes the scope via `LocalNavAnimatedContentScope` — guard previews with `LocalInspectionMode` (no default value; unguarded access throws and breaks *every* `@Preview`).
2. **sharedElement vs sharedBounds (the whole rule):** `sharedElement` = the *same* content moving through space (images/icons, hero transitions; clips to bounds during flight) · `sharedBounds` = **visually different content sharing an area** (container transform, text — font size/width/line breaks differ between list and detail, and clipping makes text vanish mid-transition; box morphs, content stays visible; has `enter`/`exit` params). Text → always sharedBounds. Modifier order matters (size-affecting modifiers after the shared modifier use pre-morph constraints — mismatched padding between the two sides = visual jumps); no built-in shape-to-shape animation (square→circle) — sharedBounds + `animateEnterExit`.
3. **Sync the timing:** bounds morph and the content cross-fade should share duration+easing (fade landing first = destination pops sharp; morph first = sharp card under fading text). 500 ms default; 200 = snappy preview, 900 = cinematic; FastOutSlowIn matches a released finger, Linear feels mechanical, EaseOutBack overshoot = playful only. Keep the key's partner findable on both sides of the swap — set it *before* navigation.
4. **iOS reality:** SwiftUI's `matchedGeometryEffect` (iOS 14+) slaves frames within one screen layer — during a cross-fade the travelling hero gets progressively occluded ("moves most of the way, then fades"); production wrappers use a **FLIP overlay** (copy flies above both screens, real elements hidden). `morph="position"/"size"` are exact on iOS, full-bounds-only on Android. `@ExperimentalSharedTransitionApi` on iOS/CMP is moving — expect migrations. **Neither platform morphs between two same-chrome native stacks/tabs** (the native renderer animates the swap itself — plan tab→stack or chromeless transitions instead).

### Motion in data visualization (explain the change, don't decorate it)

Chart animation earns its place when it **preserves the viewer's mental model across a data change** — a bar grows, a line extends, a point moves. Without it, users compare two mental snapshots (**change blindness**). A flashy entrance that redraws every mark from zero does the opposite: delays comparison and forces a re-read.

1. **Object constancy (Bostock's rule):** every element meaning the same data point before and after must be **the same element, moved** — key your data joins by identity ("Ohio stays Ohio"), never by index (join-by-index silently turns bar 3 into whatever bar 3 now represents). **FLIP** (measure → change layout → animate the difference) is the mechanism. Bound it honestly: animation only when it enhances understanding — **unrelated quantities = cut or cross-fade**, bars flying between two unrelated metrics look expensive and mean nothing.
2. **What animates, what doesn't:** same categories over time → keep marks, animate values · categories themselves change → fast redraw is fine, but never *pretend* continuity · **axes, labels, units, title stay still** during value updates; a **silent rescale makes small changes look dramatic** — if the scale changes, say so · keep legend stable, don't reorder unless order is the story · bars grow **from the zero baseline** (sliding in from the side breaks the data relationship; y-axis starting at 90 + animation = physical-feeling exaggeration).
3. **Reading-order choreography (Lasseter staging applied):** one idea per beat — title/axes first and still → reference value → data in the direction time flows (L→R) → the key figure last with the **longest hold** (once it lands, hold at least as long as reading the number aloud twice — the first thing editors cut is the most valuable second). **The insight bar builds first and lingers longest**; 3–5 key figures max (if the takeaway isn't clear in 10 s, there's too much data).
4. **Interaction & honesty:** hover/select/filter transitions **short and interruptible** (throttle, let latest input win — no queued animation per point) · reduced motion → instant value updates or short cross-fade · provide table/text summary; keyboard-reachable points announce selected value · never encode categories by color alone · **bars from zero, figures verified before production** — motion makes distortion *more* persuasive, and animated charts get clipped and quoted without your context · build from CSV/JSON (re-render next quarter with identical easing/timing so returning viewers read faster).

### Predictive back & gesture-driven transitions (Android)

Back is no longer a click — it's a **cancellable swipe whose progress drives a preview** of where you'll land (peek previous screen, home, or sheet). The framework must know *before* the gesture completes, so **back handlers live as objects in a collection**, one enabled interceptor wins, and `onBackPressed()`/`KEYCODE_BACK` interception is dead (Android 16: not called, not dispatched).

1. **Migration contract:** register `OnBackPressedCallback` on `OnBackPressedDispatcher` (AndroidX — backward compatible, recommended over platform `OnBackInvokedCallback`) tied to a LifecycleOwner · **`isEnabled` must derive from observable UI state** (`uiState.hasUnsavedChanges` via StateFlow/Compose state), *not* imperatively toggled — that's how the system knows whether app or OS handles back · callbacks single-responsibility, most-recent-enabled wins · **never copy `onBackPressed()` logic wholesale into a callback**: a consuming callback disables all others *and the system preview animations* — analytics/logic on back must move to `OnBackStackChangedListener`/back-stack observation, or Android 16's `PRIORITY_SYSTEM_NAVIGATION_OBSERVER` (non-consuming, still suppressed while any consumer is active — use only for side effects) · manifest `android:enableOnBackInvokedCallback` = migration valve (app-level default, per-activity override for gradual rollout; false disables system animations + platform callback but AndroidX still runs).
2. **Driving the animation:** **Compose:** `PredictiveBackHandler(enabled = sheetIsOpen) { progress: Flow<BackEventCompat> -> ... }` — collect `event.progress` (0→1) to move UI, commit on flow completion, `catch (CancellationException)` → reset (gesture cancelled). **Views:** `handleOnBackStarted/Progressed/Cancelled` (API 34+) + `handleOnBackBackPressed` commits. Let sheets/dialogs close *with* the gesture — never snap at release. Reference motion (one implementation): current screen scales to ~90%, slides up to 24 px from the swipe edge, corners round to 28 px, previous screen revealed under a fading scrim; **release commits in ~200 ms, cancel returns in ~150 ms**; sheets preview downward; **reduce-motion = no preview, back happens on release**.
3. **What you get for free:** system back-to-home/cross-task/cross-activity animations when opted in and *not* consuming (Android 15+: on by default for supporting apps, no developer option anymore) · standard components (Fragment/NavController, Material motions ≥1.12: FadeThrough, SharedAxis, Fade) animate in step with the gesture once AndroidX fragment 1.7 + transition 1.5 are in · don't imitate the system cross-activity transition with fragment transitions — use the full-screen surface transition instead.
4. **Testing:** Android 13/14 = developer option for back-to-home preview; 15+ = default for opted-in; drive tests with progress values (scale, previous-screen visibility, cancel reset) · three-button back still works · iOS: swipe-back remains a navigation-controller system gesture — same principle (interactive pop follows the finger), give sheets a matching drag-to-dismiss.

### Drag, fling & overscroll physics (platform feel is a contract)

Custom scroll/drag feels wrong the moment its decay curve mismatches the platform users' muscle memory. **Two canonical models:** iOS `UIScrollView` = **exponential decay, velocity × 0.998 per ms** (smooth, long tail) · Android `OverScroller` = **friction spline** (logarithmic decay + cubic-bezier ease-out; `ViewConfiguration.getScrollFriction()` = 0.015; density folds into the coefficient). Measured consequence: a UIKit-decay fling on Android travels **1.2–9× farther** than Android's own scroll views at the same speed (worst at slow flicks) — "too sensitive" complaints are usually *wrong curve*, not wrong sensitivity.

1. **Build from real gesture velocity:** release velocity via least-squares quadratic over the **last ~100 ms** (Android's VelocityTracker LSQ2) — not per-frame averages · Android `FlingAnimation` (dynamicanimation): `setStartVelocity` from the gesture (define in dp/s, convert to px/s for density independence), `setMin/MaxValue` for bounded properties (ends at bounds automatically), `friction` (default 1; ~1.1 typical), `setMinimumVisibleChange` for custom properties (formula: property range ÷ pixel range) · velocity in **dp** keeps behavior consistent across densities.
2. **Overscroll is the container's policy, deceleration is the physics:** edge effects (bounce/glow/stretch) belong to the scroll container — Android `EdgeEffectFactory` on RecyclerView: `onPull` translates by pull distance (e.g., 0.2× width), `onRelease` springs back (SpringAnimation, medium-bouncy/low-stiffness), `onAbsorb` receives leftover fling velocity (e.g., 0.5× velocity → bounce) · suppress the default glow by overriding `draw()` · past an edge, hand fling speed to the rubber band, don't stop dead.
3. **Interruptibility & bounds:** cancel/replace in-flight animation on new input (never queue) · fling ends when velocity's visible change drops below threshold (or hits min/max) · gesture cancel (finger down mid-fling) must return control instantly · reduced-motion: collapse to direct manipulation with minimal inertial tail.
4. **Cross-platform rule:** on Android, match OverScroller's spline; on iOS, UIKit's 0.998 decay — port each platform's curve (both are documented/transcribed in AOSP/UIKit) rather than inventing one; verify with a stopwatch test: same flick on your list vs a stock list should land within a row or two. Sheets/drags share the same contract: follow the finger 1:1 during drag, release into physics, cancel restores.

### Rive vs Lottie (interactive vector animation, 2026)

**Decision rule:** **Lottie** for *linear* animations authored in After Effects (loaders, icon loops, marketing moments) — especially if the team already lives in AE · **Rive** when graphics must *react* to input or live data, adapt to any screen, or run across app + game engines from one file · **CSS/SVG first** for simple stuff (loading a 50–60 KB runtime to animate a heart button is an antipattern that hurts CWV — 0 KB native is a feature).

1. **Architecture difference (the real one):** Lottie = passive **timeline** (JSON keyframes; interactivity bolted on by playing segments/swapping files; `.lottie`/dotLottie adds click/hover triggers + zips assets ~70–80% smaller, WASM player parses 2–3× faster than raw JSON — migrating to `.lottie` is a free win) · Rive = **state machine inside the file** (named states, boolean/number/trigger inputs, transition rules — designer owns interaction logic; dev just writes inputs; re-export with same input names = drop-in replacement) + **Data Binding** (color/size/text/lists update at runtime from app data).
2. **Weight & performance:** Rive runtime ~80–100 KB gzipped WASM (some builds ~140–200 KB) vs Lottie ~50–130 KB JS — but **files**: Rive binary often **10–15× smaller** than Lottie JSON (240 KB → 16 KB; CARS24 −90%; Duolingo 15×) · combined budget (runtime + file): Rive ~160–250 KB vs Lottie ~250–370 KB · rendering: Rive = own GPU renderer (Metal/OpenGL/WebGL2, one code path — same output everywhere); Lottie = per-platform (Core Animation offloads to render server → shows 0% CPU in *your* process while it still costs; JSON parse blocks the main thread, 20+ instances → GC pauses; measured: 60 FPS Rive vs 17 FPS Lottie on an old Android in one RN test) · memory: measure app+render-server together on iOS or Rive looks unfairly heavy.
3. **Maturity trade-off:** Lottie mobile runtimes = ~a decade of production quirks documented · Rive runtimes solid but younger · AE→Rive editor is a learning curve for motion designers · Rive reaches Unity/Unreal/consoles; Lottie doesn't.
4. **Shared obligations:** **neither respects `prefers-reduced-motion` by default** — wrap both: `matchMedia('(prefers-reduced-motion: reduce)')` on mount → static fallback (Rive teams: idle-frame SVG; Lottie: poster/first frame) · same wrapping pattern, implementation cost is yours · profile on low-end devices with realistic instance counts, not one mascot on a laptop.

### Reduced motion (a design strategy, not a kill switch)

The preference exists for vestibular disorders/migraine/sensitivity — large **peripheral** movement causes real harm. `prefers-reduced-motion: reduce` means **"less motion," not "no motion"**; the goal is *remove all non-essential motion*, not all change (abrupt state changes make interfaces harder to follow).

1. **The essentiality test (WCAG 2.3.3, AAA):** interaction-triggered motion must be disableable **unless essential** — essential = removing it fundamentally changes information/functionality *and no conforming alternative conveys the same result*. Color/blur/opacity changes that don't alter perceived size/shape/position aren't "motion animation" under WCAG. Scorecard: loading spinner = essential *if* the only progress indicator (prefer pulsing dot/static bar) · determinate progress bar = essential (grow via width, no shimmer) · hover scale/page slide/parallax/scroll fly-ins/skeleton shimmer/error shake/confetti = **not essential** (color change, straight fade, static grey block, red border + `aria-describedby`) · route transitions (push/zoom/shared-element flight) = suppress in most products (direct swap or restrained fade) · **scrolling itself is essential; added parallax/scroll-linked zoom are separate effects** — and scroll-driven CSS animations count too (wrap in the query, `animation-timeline: none`).
2. **Implementation patterns:** **additive/motion-safe-by-default** (preferred): author animations *inside* `@media (prefers-reduced-motion: no-preference)` — unknown-preference browsers get the calmer experience, no accidental motion · defensive override as fallback: zero-out durations globally (`0.01ms` not `0` — preserves `transitionend` for JS state machines) · **targeted replacements**: movement → opacity/color (compositor-safe both ways); if it must move, cut distance to ~10% · JS: `matchMedia(...).matches` + **listen for `change`** (user toggles mid-session) · library hooks (`useReducedMotion`) → `transition: {duration: 0}` · smooth scrolling → `auto` under reduce · **gate heavy JS scroll handlers** with `no-preference` checks, fall back to instant scroll.
3. **Beyond the media query:** WCAG **2.2.2** autoplaying/looping content >5 s needs pause/stop/hide (media query doesn't cover continuous background motion) · **2.3.1** three-flashes threshold (separate check) · iOS/macOS HIG Reduce Motion: tighten springs (less bounce), keep gesture-coupled motion, avoid animated depth/blur-in, axis moves → fades · offer an **in-page motion toggle** on animation-heavy sites (some users never change system settings) · native: Android has no system-level reduce-motion API — ship in-app "Calmer motion" (per M3 Expressive finding); `animation: none` on pseudo-elements for web.
4. **Process:** inventory motion by trigger (load/timer/scroll/hover/focus/route/drag/media, incl. third-party) → classify essential effect-by-effect → suppress non-essential (prioritize position/size/shape changes) → constrain retained essential motion (user-coupled, no overshoot, pause where applicable) → run 2.2.2/2.3.1/2.3.3 as **separate** checks (passing one ≠ others) → **test twice: setting off and on** · axe doesn't catch reduced-motion misses — write a custom assertion on animated elements.

### Animation performance (16.7 ms, the compositor, and will-change discipline)

Frame budget = **16.67 ms @60 fps** (keep main-thread work under ~10 ms for headroom). Pipeline: style → **layout → paint** → **composite**. Only composite runs off the main thread — that's where jank dies or lives.

1. **Property cost table:** **composite-only (animate these):** `transform`, `opacity`, `filter` (mostly), `backdrop-filter` · **paint-only (medium):** color, background-color, box-shadow, border-radius · **layout-triggering (worst — recompute geometry + cascade):** width/height, top/left, margin/padding, font-size, border-width. `translateX` skips layout+paint entirely; `left: 100px` does all three every frame. Test: record a Performance trace — **purple Layout blocks every frame = wrong property**.
2. **will-change = last-mile hint, not a stylesheet habit:** promotion prevents the one-frame stutter on first frame (modal opens, menu reveals, load-time animations) — but **each promoted layer = GPU memory** (50 cards @400×300@2× ≈ 90 MB of textures; mobile shares 512 MB–2 GB CPU/GPU) → eviction → re-raster → jank *during unrelated interactions* (the classic "removed will-change and it got faster" story; also remove `translateZ(0)` hacks) · **apply via JS right before the interaction, remove on end** (`will-change: auto` ≠ removing a CSS-rule will-change — override explicitly) · never on list rows/large backgrounds/full-screen surfaces · implicit promotion means neighbors may promote too.
3. **Layout thrashing:** reads (`offsetWidth/getBoundingClientRect/getComputedStyle/scrollTop…`) interleaved with writes in a loop = forced synchronous reflow per iteration — batch all reads first, then writes · long tasks **>50 ms** are frame killers (split work, defer, avoid heavy compute during transitions/scroll) · **scroll is sacred** — any main-thread work during scroll shows immediately; scroll-driven CSS anims are off-thread (but see reduced-motion).
4. **Debug protocol:** Performance panel record → identify the hot stage (Main vs Paint vs Raster vs Compositor) → **Layout hot**: stop animating layout props, add `contain`, fix forced reflow · **Paint hot**: shrink paint area, remove heavy shadows/filters, isolate with containment, pre-render statics · **Compositor hot**: fewer/smaller layers, remove promotions → Rendering panel: **Paint flashing** (whole screen green = repaint too much), **Layer borders** (sea of orange = layer explosion), **Layers panel** (memory + *why* each layer exists) → **CPU throttle 4×** (mid-range Android = your real users) → validate on a low-end device profile · profile before adding any hint.

### Kinetic typography (text motion: budgets, technique, restraint)

**Animate the first impression, not the substance** — body copy, long paragraphs, and information-dense screens stay static. One animated moment per section; everything below the fold reads like normal, stable text.

1. **Budgets & pacing:** whole reveal **< 800 ms**; **per-character stagger ≤ 40 ms** (12 chars × 60 ms = 720 ms *before* each letter's own animation — a 3-word headline can hit 2 s) · reading-speed anchor: Netflix caps subtitles at 20 chars/s ≈ 3 short words/s — moving type reads slower, so **plan ~2 words/s**, hold counted from when text *stops* · key line rests ≈ read-aloud-twice; final line ≥ 2 s · sync to something real (scroll = most reliable; beat = 60/BPM, one word per beat at 120 BPM; **cut over beat** for type-over-video unless storyboarded) — arbitrary timers feel disconnected · **hierarchy**: only one element may be the loudest thing moving.
2. **Technique selection:** enter = decelerating `cubic-bezier(0.22, 1, 0.36, 1)` (arrive fast, settle) · **overshoot/bounce only for playful brands and ≤5-word text** (a bouncing paragraph re-fixates the eye mid-read — ask the insister to read it aloud while animating) · typing/caret = calmest, most legible (rate-match a voiceover if present) · glitch/noise = tech/night tone, unreadable until resolved (needs a hold; **inversions/flashes = photosensitivity risk — W3C 2.3.1: ≤3 flashes/s, saturated red separate**) · deformation = energy, costs legibility (2–3 short words + real pause) · sequential reveal controls reading order (setup→punchline structures) · variable-font axis morphing and scroll-scrubbed text (`animation-timeline: view()`) are native now — **CSS first; add GSAP/SplitText only for character-level choreography or multi-element scrubbed timelines**.
3. **Performance & a11y (non-negotiable):** **transform + opacity only** — never font-size/width/height/margin (layout per frame = jank, kills INP ≤200 ms budget, risks CLS <0.1) · font must load before the reveal (FOIT flash reads as broken regardless of motion quality) · **wrap everything in `prefers-reduced-motion: reduce`** (kinetic type is the *most* motion-intensive technique — compliance is most critical here) · understanding must never depend on animation timing · test on mid-range hardware / 4× CPU throttle (60 fps on an M-series lies) · fallback: static image if the animation fails to load · avoid entirely for healthcare/government/finance/legal/education contexts where comprehension beats brand.
4. **Failure modes:** motion delaying the message · looping/flickering text competing with content · too many effects (one body technique + one hero accent, plain cuts elsewhere) · animation triggering layout shift · word budget math: `length − holds(2 s final + ~1 s/key line) × 2 words/s = what survives`; cut a third (hedges, stacked adjectives, connectives), fragments one idea per screen, numerals ("3×" not "three times"), read aloud against the track — out of beats? cut again.

### List & layout animation (FLIP, stagger, when NOT to animate)

**Layout animation preserves spatial memory** when lists reorder, filters reflow, panels expand — the motion answers "where did everything go?". But not every reflow deserves a journey.

1. **FLIP (the standard recipe):** **F**irst measure old bounding box → **L**ast apply real layout change, measure new box → **I**nvert with transform to look unmoved → **P**lay transform back to zero (~200–300 ms, ease-out `cubic-bezier(0.2, 0.8, 0.2, 1)`) · only transform/opacity (layout already happened once; animating `top/left/height/margin` re-lays-out every frame) · hand-roll rarely — Motion's `layout` prop, react-flip-toolkit, View Transitions (snapshots; good for routes/shared elements) · **two traps**: `transform: scale` fakes width changes but **squashes children** (text stretches, radii fatten, shadows rubberize — counter-scale inner text, animate radius explicitly, or prefer translate-only + opacity for entering content) · **measure = forced synchronous layout** — batch *all* reads before any write or you thrash the frame · double-rAF pattern: set inverted transform with transition off → next frame enable transition → animate to zero.
2. **Choreography roles (tune separately):** **exiting item** = quick and decisive (short fade/scale/blur — dismissed) · **surviving siblings** = legible path (200–350 ms or damped spring — too fast = jumped, too slow = UI waiting on itself) · sequence: action changes one thing → **that thing responds first** → layout adapts → settle · expanding card leads, content yields · filter change: disappearing items exit *before* survivors settle.
3. **Staggered entrances:** translateY + opacity, **30–60 ms per item**, **cap at 5–6 items** (item 7+ appears with item 6 — 20 items × 50 ms = users waiting on content they can see loading), **total ≤ 500 ms** · distance→duration: <100 px 150–200 ms · 100–300 px 200–300 · 300–500 px 300–400 · full-screen 400–500 (`duration = base + distance × factor`) · **entrance = ease-out, exit = ease-in** · **one or two animated elements per page** (hero + primary content) — "everything fades and slides in" compounds: fifth element finishes at 800 ms on a page the user navigated *to* · interactions 100–300 ms, transitions 200–400, **never >500 ms for user-triggered** (under 100 = glitchy, over 400 = fighting the user).
4. **When to snap:** tiny changes (a border, a count) · user moving fast (rapid filtering — batch to the end state) · dense lists where every element performing a journey = noise · instant = a legitimate design choice; use motion **where readers need to track where objects went**, give the layout a visible path instead of a cut · reduced-motion: entrances → instant visibility, keep *feedback* animations (press states communicate system response) · test at **1× speed with your own hands**, not DevTools slow-mo.

### SVG path animation (draw, move, morph — and their traps)

Three jobs, three mechanisms: **draw** (stroke dash trick) · **move along a path** (`offset-path`) · **morph** (interpolate `d`). Prefer stroke over fill animation (stroke composites; fill repaints — paint scales with surface area).

1. **Draw-on:** `pathLength="1"` + `stroke-dasharray: 1 2` + animate `stroke-dashoffset` 1→0 · **why `1 2` not `1`**: dash 1/gap 1 with round caps paints a stray dot before the animation starts — gap 2 pushes the next dash past the end · `pathLength` avoids DOM measurement (`getTotalLength()` in a loop = style thrashing) · **multi-subpath `d` trap**: dash restarts at every `M` — subpaths draw *simultaneously* (short ones finish first); split into separate paths per `M` (relative `m` → absolute first) to draw in order · **filled icons**: keep `pathLength="1"`, trace outline with thin stroke, fade the fill in · staggered logo draws via per-path `--len` + `animation-delay` · wrap in `prefers-reduced-motion: no-preference`.
2. **Move:** `offset-path: path("…")` + animate `offset-distance: 0%→100%` — compositor-only, dozens of elements fine · **`offset-rotate: auto` is the #1 forgotten property** (arrows/cars must face travel direction; `animateMotion` does the opposite by default — `rotate="auto"` opts in) · `offset-anchor` default = center rides the path (tip-piercing arrows need `50% 0%`) · **set `offset-distance: 0%` on the base element**, not only in keyframes (else the element jumps to 0,0 first) · `url(#path)` reference for old-Safari fallback · DevTools has a Motion Path inspector (Chrome 106+) · particles = same path + negative `animation-delay` + opacity ramp.
3. **Morph:** browsers interpolate `d` by pairing numbers — **both shapes need the same commands in the same order** (same point counts) · **CSS `d: path()` = Chromium/Firefox only (Safari: shape stays put)** · **SMIL `<animate attributeName="d">` works everywhere incl. WebKit** (MDN: widely available — ignore "SMIL is deprecated" posts; but SMIL runs on the main thread → stutter when busy, vs CSS/WAAPI/Motion off-thread) · mismatched commands: CSS "jumps to the end", SMIL paints nothing, **Motion warns *nothing* and silently writes garbage shapes** (L→H/V ran "successfully" in prod) · **optimizer trap**: SVGO rewriting `L`→`H/V` breaks a matched pair at build time · genuinely different shapes → Flubber-style path mixer or Motion's native `d` (works in WebKit when written from JS) · keep morph paths **<20 nodes** (complex = slow).
4. **Tool choice:** CSS/WAAPI/Motion for transform+opacity = S-tier GPU · GSAP (~40 KB) earns its place for multi-shape morph timelines, physics easing, ScrollTrigger choreography; anime.js ~15 KB middle ground · JS "animates on main thread even when composited" — prefer CSS when the timeline fits · Motion exposes `pathLength/pathSpacing/pathOffset` motion-values for dash control · reduced-motion: `animation: none; stroke-dashoffset: 0` (show finished state).

### Animation QA (the review checklist tools can't run)

Automated tools (axe/Lighthouse/VRT) catch *some* of it; the rest needs scripted manual passes — **perceived quality ≠ measured quality** (a 58 fps animation with even pacing beats a 60 fps one with a single jarring frame; averages hide the cluster the eye sees).

1. **The per-animation review card:** **duration** <300 ms for UI (button 100–160 · tooltip 125–200 · dropdown 150–250 · modal/drawer 200–500 · marketing may run longer; touch feedback *starts* within 100 ms even if the action is still running) · **properties** transform/opacity only (layout props = fail) · **easing** custom curve, **never ease-in on UI** (starts slow exactly when the user is watching — ease-out at 200 ms *feels* faster than ease-in at 200 ms; default `cubic-bezier(0.23,1,0.32,1)`) · **interruptibility** — transitions retarget mid-flight, keyframes restart from zero (rapid-fire toasts/toggles want transitions) · **origin** contextually meaningful · **value** — removing it would make the UI *less* understandable · **consistency** — same duration/easing family as siblings · **60 fps floor** on target devices (test low-end, not the dev machine).
2. **Accessibility passes:** OS **Reduce Motion** on (iOS/macOS `isReduceMotionEnabled`; Android "Remove animations" → `ValueAnimator.areAnimatorsEnabled()`) — interface must not break, states stay clear, movement → fades (keep *feedback* — motion-as-information gets an equivalent cue, not deletion) · **focus visibility during transitions** (element animating away while focused = failure; defer focus move or pause) · **interruptibility** = WCAG 2.2.2 for >5 s loops (carousels stop on interaction/focus) · no flashes/strobes (2.3.1) · **live regions**: batch/debounce DOM updates feeding `aria-live` (animation updating the DOM repeatedly = announcement spam).
3. **The scenario scripts:** keyboard-only flow *through* a transition · screen-reader walkthrough of an animated widget · **tap mid-animation / press Back mid-transition / double-tap fast** — physics retargets, springs arrest and re-simulate; failures = teleporting drawers, swallowed taps, crashes · **background the app mid-animation, foreground** — resumes cleanly? · weak device + FrameTimingMetric/Profile GPU Rendering · **repeat-visit test** (delight #1, torture #20) · scenario time with vs without animation (Android: animation duration scale to 0).
4. **Defect taxonomy:** **frame drops** (cluster around inflation/image-decode/recomposition) · **mis-positioned end states** (tab indicator between tabs, sheet snap points off by 4–8 px — selector tests miss these; assert *final position*, framework test clocks help: Compose `mainClock.autoAdvance=false`, Flutter `pumpAndSettle`) · **interruption bugs** (OS-level — only real-device E2E catches; emulators over-report GPU smoothness) · **CPU/battery tax** (smooth animation starving the network stack; 3–4× battery drain on persistent loops) · **blocking animations** (button dead until transition ends = "taps into the void"), 2–3 s logo splash when the app is ready, shimmer over 100 ms data (flicker, not wait) · alert on **3+ consecutive dropped frames in a critical animation**, not average fps · cross-device matrix (120 Hz-tuned motion feels sluggish at 60 Hz; physics tuned for one density misbehaves on a 3-year-old tablet) · human review on real devices for perceived quality — charts can't score it; 2–3 motion-sensitive participants surface priorities technical checks miss.

## Checklists

- [ ] Motion has a stated purpose (orient / confirm / reveal / delight — pick one)
- [ ] Durations in band; >500 ms has progress feedback
- [ ] Enter = ease-out, exit = ease-in — reversing it must feel wrong
- [ ] Speed graph shaped (not default F9) for anything visible
- [ ] Reduced-motion variant preserves state meaning
- [ ] Only transform/opacity animated in hot paths; no layout properties
- [ ] Motion tokens reused — no one-off durations/easings
- [ ] Stagger ≤60 ms steps
- [ ] Decorative scroll work is CSS (0 KB); libraries lazy-loaded
- [ ] Real hardware: no dropped frames during the gesture

## Metrics

| Rule | Value |
|---|---|
| Frame budget | 16.6 ms @60 fps (8.3 ms @120 Hz) |
| Tap feedback | <100 ms; UI response <100–200 ms |
| Micro / transition bands | 150–250 ms / 250–450 ms |
| Easy Ease default influence | 33.33% |
| Snappy arrival incoming influence | 70–90% (settle 70–75%) |
| Stagger step | 30–60 ms |
| CSS/WAAPI vs GSAP vs Framer | 0 KB / ~27 KB gz / 34–46 KB |
| Scroll scripting cost | CSS 0 ms vs ScrollTrigger 2–4.2 ms (spikes 11 ms) |
| Coachmark lift | 30–50% → 80–90% gesture usage |

## Anti-patterns

- Linear easing on entrances/exits (mechanical, wrong).
- Animating width/top/margin in hot paths.
- Decorative motion in JS where CSS composites it (paying main-thread tax for a fade).
- Motion with no state meaning ("decorative bounce" everywhere).
- Deleting the reduced-motion path instead of simplifying it.
- Overshoot on destructive or blocking actions.
- Timing that only works at one frame rate.

## Gotchas

- Position shows only a speed graph until you **Separate Dimensions**.
- A strange bump in a curve is usually spatial interpolation looping — check path handles or set spatial interpolation to linear.
- `animation` shorthand wipes `animation-timeline` — declare it after the shorthand.
- View timelines can't pin, snap, or fire callbacks — that's still ScrollTrigger territory.

## Resources

- LottieFiles (Feature Checker, dotLottie): https://lottiefiles.com · dotLottie players: https://lottiefiles.github.io/dotlottie-web/
- Rive (state machines): https://rive.app
- GSAP (free since 2025, ScrollTrigger): https://gsap.com/docs/v3/ · GreenSock license: https://gsap.com/licensing/
- Web Animations API: https://developer.mozilla.org/en-US/docs/Web/API/Web_Animations_API
- Scroll-driven animations spec: https://drafts.csswg.org/scroll-animations/ · View Transitions: https://developer.mozilla.org/en-US/docs/Web/API/View_Transitions_API
- caniuse WebGPU: https://caniuse.com/webgpu · LoAF: https://developer.chrome.com/docs/devtools/performance/long-animations
- Adobe AE animation basics: https://helpx.adobe.com/after-effects/using/animation-basics.html
- View Transitions (MDN): https://developer.mozilla.org/en-US/docs/Web/API/View_Transitions_API · `@view-transition`: https://developer.mozilla.org/en-US/docs/Web/CSS/Reference/At-rules/@view-transition · Baseline: https://web.dev/baseline
- Motion (formerly Framer Motion): https://motion.dev/docs · springs reference: https://motion.dev/docs/react/spring
- The 12 principles (Thomas & Johnston, *The Illusion of Life*) · web mappings: https://github.com/dylantarre/animation-principles
- easings.net (cubic-bezier gallery): https://easings.net
- Chrome scrollytelling guide: https://developer.chrome.com/docs/modern-web-guidance/guides/ui-behaviors/scrollytelling · MDN scroll-driven animations: https://developer.mozilla.org/en-US/docs/Web/CSS/CSS_scroll-driven_animations
- Wroblewski, Avoid The Spinner: https://www.lukew.com/ff/entry.asp?1928 · Viget skeleton experiment: https://www.viget.com/articles/a-bone-to-pick-with-skeleton-screens
- web.dev Baseline entry animations: https://web.dev/blog/baseline-entry-animations · MDN @starting-style: https://developer.mozilla.org/en-US/docs/Web/CSS/@starting-style
- HIG Playing haptics: https://developer.apple.com/design/human-interface-guidelines/playing-haptics · Android haptics principles: https://developer.android.com/develop/ui/views/haptics/haptics-principles
- Compose shared elements: https://developer.android.com/develop/ui/compose/animation/shared-elements · SwiftUI matchedGeometryEffect: https://developer.apple.com/documentation/swiftui/matchedgeometryeffect(id:in:properties:anchor:)
- Bostock, Object Constancy: https://bost.ocks.org/mike/constancy/ · Lasseter, Principles of Traditional Animation Applied to 3D Computer Graphics (1987)
- Android predictive back: https://developer.android.com/guide/navigation/custom-back/predictive-back-gesture · Compose PredictiveBackHandler: https://developer.android.com/develop/ui/compose/predictive-back
- FlingAnimation: https://developer.android.com/develop/ui/views/animations/fling-animation · SpringAnimation: https://developer.android.com/develop/ui/views/animations/spring-animation
- Rive vs Lottie: https://rive.app/blog/rive-as-a-lottie-alternative · dotLottie: https://lottiefiles.github.io/dotlottie-player/
- WCAG 2.3.3: https://www.w3.org/WAI/WCAG22/Understanding/animation-from-interactions.html · MDN prefers-reduced-motion: https://developer.mozilla.org/en-US/docs/Web/CSS/@media/prefers-reduced-motion
- web.dev compositor: https://web.dev/articles/stick-to-the-compositor-only-properties-and-manage-memory · Chrome Performance panel: https://developer.chrome.com/docs/devtools/performance
- W3C 2.3.1 flashes: https://www.w3.org/WAI/WCAG22/Understanding/three-flashes-or-below-threshold.html
- FLIP (Paul Lewis): https://aerotwist.com/blog/flip-your-animations/ · Motion layout animations: https://motion.dev/docs/react-layout-animations
- CSS offset-path: https://developer.mozilla.org/en-US/docs/Web/CSS/offset-path · Motion SVG: https://motion.dev/docs/svg-animation
- Material motion durations: https://m3.material.io/styles/motion/easing-and-duration · WCAG 2.2.2: https://www.w3.org/WAI/WCAG22/Understanding/pause-stop-hide.html

## Deep reference

- `docs/liquid-glass-design-guide.md` — search: `easing`, `motion`, `duration`, `reduced-motion`, `spring`, `keyframe`, `stagger`, `liquid glass` (Parts 1–60 for glass motion vocabulary).
- Corpus blocks: Parts 1–140 (frame budgets, motion), 372–407 (component motion), 432–441 (platform motion rules).
