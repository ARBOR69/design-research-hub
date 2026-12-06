---
name: ui-design
description: "Load when designing or reviewing interfaces — components, layout, typography, color, visual hierarchy, states, content, or design-system and token work. Use when the task mentions UI, design systems, dark mode, contrast, or component anatomy."
license: MIT
metadata:
  version: "3.7"
  corpus: "liquid-glass-design-guide Parts 1-431"
---

# UI Design Skill

Distilled from the Liquid Glass Design Guide (fundamentals + components + content blocks) + 2026 design-system research. Deep-reference the corpus via the map at the end.

## Principles

1. **Hierarchy decides everything.** Hero → trust → proof → action. One primary CTA per viewport, sticky on mobile, repeated at natural decision points. Squint-test before pixel-review.
2. **Components have researched anatomy:** cards = 5 layers (container, media, content, meta, action); dropdowns fail at Baymard 82%/31% (label clarity); accordions 5–8 items; tooltips follow WCAG 1.4.13 (hoverable/dismissible, never the only path); modals cost ~23 min recovery — prefer inline; steppers ≤4 visible states; badges cap at 99+; snackbars with Undo beat confirmations for reversible actions.
3. **Defaults carry policy:** toggles OFF for consent-y things, ON only for genuine conveniences; pre-select the safe/recommended option; "select all" must be explicit.
4. **Typography is measurable:** measure 45–75 chars, x-height ≥49–52 px for reading UI, one family two roles or a deliberate contrast pair, tabular numerals for data, six-step dense-dashboard ladder (11–24 px), balance/pretty wrapping for headings.
5. **Color is a system:** ≤6 hues + lightness in OKLCH for data viz, APCA-verified pairs (4.5:1 normal / 3:1 large & icons per WCAG 2.2 AA), status = color + icon + label, one seed → full light/dark scheme (Material 3 roles: primary, surface, onSurface…), never re-derive dark by inverting.
6. **States are the product:** every component ships default/hover/focus/active/disabled/loading/error/empty. Skeletons (2.29–2.82 s tolerance) beat spinners; honest progress (indeterminate ≠ fake %).
7. **Evidence beats taste:** Von Restorff 15–40% lift for the isolated element; endowed progress 34% vs 19%; peak-end r ≈ 0.581 shapes recall; progressive disclosure +80% task completion; visible nav beats hamburger (+106% task time cost); carousel hero 40.53% vs static 2.06%; ratings +0.12 stars, negatives −86% weight. Design the moments, not just the screens.
8. **Design systems in 2026 are contracts, not galleries.** Token adoption hit **84%** of teams (up from 56% a year earlier) but only **~40% run a real pipeline** — the rest hand-sync, which is exactly where breaking changes slip. Mature systems re-scope from documentation to **governance**: tokens as the single legal source for a value, component prop APIs versioned like a public SDK, a11y encoded as build-failing checks, and a named human owner per token/component (committee governance drifts back to docs within a year).
9. **Token architecture is three layers, each referencing only the layer below:** *primitive* (grey-50, blue-700, size-16) → *semantic* (background-subtle, text-critical, spacing-md) → *component* (button-bg-primary → action-color). Components reference **only semantic** — a primitive on anything interactive is how dark mode breaks in month six. Foreground/background tokens generated and checked as contrast pairs = structural half of a11y. Standards: **W3C DTCG 2025.10** (first stable, Oct 28, 2025): `$value`/`$type`/`$description`, `{alias}` syntax, composites (typography/shadow), circular refs invalid.
10. **Accessibility compounds:** 94.8% of home pages show detectable WCAG violations, mostly repeated component-level errors (missing focus rings, modal keyboard traps, unlabeled inputs). Fix the button once in the shared library and every screen inherits it. WCAG 2.2 became the required standard for the European Accessibility Act on **Jun 28, 2025** (+9 criteria over 2.1). Encode the larger friendly target (44 pt/48 dp) in the primitive so no product team must remember it.

## Workflows

### Designing a new screen
1. One-sentence job + success metric.
2. State matrix *before* visuals (empty/loading/populated/error/offline/permission-denied).
3. Hierarchy with real content (no lorem) at mobile width, thumb-zone placement.
4. Tokens only — no one-off values; semantic layer only.
5. Annotate behavior: animation, optimism, irreversibility.
6. Checklist → 5-user test on the top task.

### Design-system contribution
1. Start from the consumer's code, not your diff — if an unchanged consumer render/behaves differently, it's **major**; new token/variant/optional prop with back-compat default = **minor**; API-untouched bugfix = **patch**. Independent versioning per package (tokens change on a different rhythm than components — Changesets in a monorepo).
2. Announce deprecations the day you decide them; deprecated stays functional with a warning for ≥2 minor releases before a major removes it.
3. Same gates for humans and AI: token-lint (fails CI on raw values) → visual regression → a11y checks → API contract check, all in **one** pipeline (gates in different places get bypassed independently).
4. IBM Carbon's contribution ladder: Light (tweak) / Medium (guidelines) / Heavy (new component) — heavy gated by steering committee, WCAG AA + docs required before entering the shared library.

### Design review
State matrix → squint-test hierarchy → APCA contrast → real strings/edge cases → motion + reduced-motion → handoff annotations.

### UX writing pass (microcopy)

1. **Voice chart first:** pick 3 axes and lock positions — Formality (formal↔casual), Reverence (reverent↔irreverent), Expertise (expert↔beginner). "Casual-but-respectful, beginner-friendly, mildly irreverent" is a brief; "friendly" is not. Voice is constant; tone flexes by context.
2. **Tone matrix:** onboarding warm+specific → recoverable error honest+actionable → outage honest+transparent → success **restrained** ("Changes saved.", never "Amazing work!") → destructive explicit with **count + reversibility** ("Delete 3 items? You'll have 30 days to restore them") → paywall informational, never shaming.
3. **Labels:** verb + noun ("Create account", "Download invoice (PDF, 120 KB)"); never Submit/OK/Click here/Continue-alone; the destructive-dialog test is *readable without the question* — "Keep editing / Discard changes" beats Yes/No. One word per action across the whole flow ("Continue" on step 2 ≠ "Next" on step 3 — synonyms read as different actions).
4. **Errors (highest-stakes copy — read while frustrated):** what happened + how to fix, no blame, no jargon/codes/stack traces, avoid "we" (ambiguous who), inline next to the field (WCAG 3.3.1: red border alone fails — text required). Baymard: **31% of sites have no inline validation at all**; don't validate prematurely, remove the error the moment input is corrected, use positive validation.
5. **Empty states by cause** (not one state): first-use = name the missing thing + setup action; filtered-out = "No orders match these filters" (not "No orders yet" when orders exist); cleared-out = acknowledge the change; permission = plain language.
6. **Loading:** name the operation + expected duration ("Generating report. Usually 20–40 seconds.") + Cancel. **Deletion test:** remove the line — if meaning, clarity, safety, or tone don't get worse, keep it removed.
7. **Systemic signal:** when the same error fires for a large share of users, the copy is not the problem — redesign the interaction (a date picker that makes bad input impossible beats any "Invalid date format").

### Focus, keyboard & live-region pass

1. **DOM order = focus order.** Source order matching visual reading order makes 2.4.3 correct for free; CSS reordering (`order`, grid placement) does *not* move focus — mismatch is the classic failure. Prefer native `<button>`/`<a>`/`<input>` (focusable + operable with zero tabindex); `tabindex={0}` only for genuine custom controls *with* key handlers; **positive tabindex values are almost always a defect.**
2. **Focus moves only on user action, only to visible things** (else 3.2.1 On Focus). Announce instead of moving with a live region. Rules: modal opens → focus in, Tab cycles inside, page behind inert, **Escape exits** (a trap with no keyboard exit fails 2.1.2), close → focus returns to trigger; delete a row → focus neighbor *before* DOM removal (`tabindex={-1}` container + live announcement); SPA route change → focus new page heading + update title.
3. **Composite widgets = one Tab stop:** tabs/toolbars/menus/grids use **roving tabindex** (one item `tabindex="0"`, rest `-1`, DOM focus follows arrows) or `aria-activedescendant` when focus must stay in a text input (combobox). Follow APG key bindings exactly.
4. **Focus visibility:** `outline: none` with no replacement is the #1 cause of failure — check links in text, buttons on colored banners, inputs in dark footers. WCAG 2.2 AA needs visible; AAA 2.4.13 (size + contrast) is a good target. New in 2.2: **2.4.11 Focus Not Obscured** — sticky headers must not fully cover the focused field (`scroll-margin-top`).
5. **Live regions are precision instruments:** mount a *stable* region first, update its content later (same-tick insert may never announce — no standard fixed delay exists; never clear-and-reinsert on a timer). `role="status"`/`aria-live="polite"` for counts and saves; `role="alert"` **only for critical interruptions** — not routine validation. `aria-atomic="true"` when the whole phrase provides context. Region must never be `display:none`/`aria-hidden` while expected to announce; keep it narrow (announce "18 results found", not the whole results list). Session timeout needing a response → full `alertdialog` pattern, not an assertive toast.
6. **Skip link** is the first focusable element (visually hidden until focused). Test matrix: Tab through everything → Enter/Space activates → Escape closes overlays → arrows drive dropdowns → focus cycles inside modals.

### Dark theme palette build

1. **Never #000000 base.** Pure white-on-black = 21:1 → **halation** (glyphs glow/bleed, worst for astigmatism), **OLED smear** on scroll (pixels take ms to wake), and *nowhere to go for elevation*. Base **#121212** (Material; band #0E–#16 works) keeps pixels alive and leaves headroom.
2. **Elevation ramps *lighter* in dark:** L0 canvas #121212 → L1 cards #1E1E1E → L2 modals #2C2C2C (~7% → 12% → 17% lightness steps; tinted grounds keep hue, step lightness). Shadows can't read on black — use surface lightness (semi-transparent on-surface overlay), not light glows.
3. **Re-tune accents, don't reuse:** light-mode accents are dark+saturated for white backgrounds; on dark they fail contrast *and* vibrate. Use **lighter, less saturated** variants — electric blue #0000FF: 8.59:1 on white → **2.18:1 on #121212** (fails); its dark variant #8AB4F8: 8.89:1. Prefer tones 200–50 over 900–500; desaturate primaries so they pass AA at *every* elevation.
4. **Text via opacity tiers** (Material + Apple agree — free hierarchy, inherits surface): high emphasis `rgba(255,255,255,0.87)` (14.19:1), medium `0.60` (7.16:1), disabled `0.38`. Body weight **≥400** (thin strokes bloom on dark; avoid 300-). Surface must be dark enough that white at highest elevation still clears **15.8:1** → 4.5:1 holds everywhere.
5. **Check every pair at every elevation, per theme** — "passes in light" says nothing about dark. Text 4.5:1, large text/UI borders/focus rings 3:1, accents-as-text 4.5:1. Test the *real* surface (error color mostly sits on cards, not canvas). APCA treats light-on-dark differently from dark-on-light — use it alongside ratio. Distinguish secondary text by size/weight/place, not just dimming; underline links in running text (lighter link color alone loses separation).
6. **Verify on OLED *and* LCD** with system Reduce Transparency/Increase Contrast on; NN/g: dark mode helps low light but **slows reading on long-form** — keep light as default for reading-heavy products.

### Navigation & information architecture pass

1. **Numbers that hold:** primary nav **5–7 items** (cognitive overload past 6–7; below 5 almost any pattern works, above 8 needs grouping/progressive disclosure) · depth: primary conversions ≤3 clicks from home, typical depth map 0→1→2→3 · dropdowns **max 2 tiers** (cascading sub-submenus = accidental closes and wrong picks) · mega-menu columns **6–8 items each**, cap ~30 visible, consistent column count, one featured slot · mobile bottom tabs **3–5** (sixth becomes a useless "More").
2. **Simple dropdown vs mega menu:** simple for <30–40 pages, linear journeys, search-first, mobile-first (keyboard-accessible by default) · mega for 8–20+ top-level categories, simultaneous orientation, cross-category comparison. Group under bold subheadings — an unheadlined mega menu is a wall of links. Organize by **user tasks, not org chart or product taxonomy**.
3. **Labels:** plain descriptive words beat branded cleverness every time ("Services", "Case Studies"); eliminate internal jargon; **scent trail** — every page offers clear next steps matching intent; when scent breaks (click "Enterprise", land on nothing about it) users backtrack or leave. Multiple paths to the same content; kill orphan pages; surface high-conversion buried pages into primary nav via analytics.
4. **Interaction mechanics:** hover-intent 200–300 ms before open/close; close on **outside click + deliberate hover-out** (not mouse-leave alone); never cover the whole screen with an open mega menu; caret icon distinguishes links-from-submenu-openers; hover-only content needs focus/touch equivalents (`:focus-within`), Escape closes + returns focus, arrow keys navigate, `aria-expanded`.
5. **Breadcrumbs:** for ≥3-level hierarchies, e-commerce, docs; above the h1; current crumb = last, **not a link**, `aria-current="page"`; `<nav aria-label="Breadcrumb">`; truncate middle on narrow viewports (root + last two); add BreadcrumbList JSON-LD (rich snippets replace raw URLs in SERPs).
6. **Desktop hamburger is a failure mode:** ~39% slower task completion, discoverability roughly halved vs persistent nav — reserve drawers for occasional-use surfaces; desktop hamburger is never appropriate for high-engagement products.

### Design tokens: Figma variables → code sync

1. **Three tiers stay true in Figma:** primitives (raw values, hidden from designers' pickers) → **semantic** (`color/text/primary`, jobs not hexes) → component tokens. Semantic variables alias primitives; theme modes switch by **mode columns in a collection** — components reference only semantic paths, so dark mode = one attribute flip (`:root` light / `[data-theme="dark"]` dark, each defining the same custom properties).
2. **Naming = the contract:** lowercase, hyphens, no spaces/emoji (Figma's own example: emoji-prefixed `Blue 0000FF` → `--blue-0000FF`, matching nothing) · set **code syntax for Web** per published variable to your exact CSS name · `color/text/primary` ↔ `--color-text-primary`. DTCG (W3C, stable 2025.10) is the shared file format: `$value`/`$type`, aliases `{color.blue}`; Figma imports/exports modes as DTCG JSON since Oct 2026 — but **composites (typography, shadow, gradient) have no variable type** (they stay Figma *styles*), dimension import is px-only (rem needs a transform), and one name collision = only the first imports.
3. **Sync routes:** native **Export/Import mode** (manual DTCG, any plan) · **REST API** (CI automation — requires full seat in an **Enterprise** org) · **Tokens Studio** plugin (Git sync to GitHub/GitLab; folder = multi-file per set is paid; DTCG output needs SD-Transforms config) · Figma's `variables-github-action-example` (pull → PR, push back; neither deletes cross-side removals — test file first). Without Enterprise, a human triggers export — pair with a PR template.
4. **PR pipeline:** export → normalize (sort keys, drop tool metadata so diffs show real changes) → **designer approves values, engineer approves adds/removes/renames** → token build (Style Dictionary 4 reads DTCG natively) → render key components in every mode vs approved screenshots → merge code **and** publish Figma library with the PR linked.
5. **Hygiene:** `Check designs` scans pages for hard-coded colors/radii/padding missing tokens · migrate color first (bind styles→variables, styles keep working), spacing field-by-field · never delete an old collection while layers still bind to it · decide token ownership before sets fill with duplicates.

### Form design & validation timing

The rule (NN/g): **never tell someone they are wrong before they have finished being right.**

1. **Labels:** visible label **above** the field (Penzo eye-tracking: top-aligned = fewest fixations, fastest completion) — a placeholder is not a label (disappears when typed, low contrast, looks pre-filled; floating labels worsen this: tiny text, cropped long labels). Associate via wrapping `<label>`/`for`; click focuses the field; `fieldset/legend` for groups.
2. **Timing matrix:** while typing, first time → **nothing** (don't flag an email invalid at the second letter) · on blur after input → validate (they consider it finished; only for unambiguous formats: email/phone/postcode) · while typing *after* an error shows → re-validate live, clear the instant it's valid · on submit → validate everything, focus first invalid, show all errors at once · always again on the server (client checks are for humans, not security). Never mark empty required fields `aria-invalid` before a real failure (hostile); `:user-invalid` is the CSS native for "after interaction."
3. **Error copy:** lead with the fix, not the failure — "Use at least 12 characters. You have 8" > "Password does not meet requirements" · anchor to the field (`aria-describedby` + `aria-invalid`; dynamic messages `role="alert"` *or* `aria-live` — never both) · **never color alone** (red + icon + text; ~8% of men are colorblind) · keep what they typed — clearing on failed submit is the most reliable way to lose someone (GOV.UK hard rule).
4. **Submit button:** disable **on** submit with a visible reason (kills triple-submits); never disable *before* submit as a validation device (no reason given = field hunting). Prefer error summary at top (focusable, links to fields) + inline errors together.
5. **Autofill & paste:** right `autocomplete` tokens (autofill users complete **71% vs 59%**, abandon 75% less) · autofill fires change but often not blur — validate already-populated fields on mount · normalize pasted formats (spaces/dashes), don't reject · permissive on non-critical international formats, vendor-validated for critical (address) · multi-step: validate the step on Next, remember state across steps. `autocomplete="off"` is ignored by browsers anyway — don't fight password managers. WCAG 2.2 anchors: 3.3.1/3.3.2/3.3.3, 1.3.5, 3.3.7, 3.3.8 (let password managers paste).

### HIG 2026: Liquid Glass in practice (selective, readable, controllable)

Apple's 2026 guidance hardens what WWDC25 introduced. Core stance: Liquid Glass is a **functional layer for controls and navigation floating above content** — "Don't use Liquid Glass in the content layer."

1. **Where it goes:** tab bars, toolbars/nav bars, sidebars, sheets/popovers, FAB (sparingly), slider knobs (only while touched) — **not** lists, cards, cells, app backgrounds, photos/video (glass goes *over* media, not instead of it). Never **glass-on-glass** (stacking = clutter; overlay elements use fills/transparency/vibrancy so they read as part of the material). Avoid content↔glass intersections in steady state — reposition/scale content instead.
2. **Regular vs Clear:** Regular = the default, adaptive, legible anywhere (glassEffect() uses it) · Clear = permanently translucent, **only** over media-rich content where a dimming layer won't hurt the content and the content above is bold/bright (35% dark dimming over bright media; localized dimming for small footprints). Never tint everything — tint = emphasis for primary actions only; when everything is tinted, nothing stands out (color belongs in the content layer).
3. **Contrast discipline (2026's explicit advice):** test over the **worst background it will ever float over** (bright white photo, black body text scrolling under, saturated imagery, brand color) × **every state**: default, slider clear end, slider tinted end, Reduce Transparency, Increase Contrast, dark mode. Measure with Accessibility Inspector against WCAG AA (4.5:1 <17pt, 3:1 ≥17pt/bold) against the *lightest pixel after blur* on the brightest realistic content — not the hero mockup. Use **regular** for real text; system label colors (never quaternary on thin materials); color on a primary button's *background*, not its label; glass must never carry affordance alone (shape + label read without the highlight).
4. **User controls are overrides, not suggestions:** iOS 27's system transparency slider (ultraclear→fully tinted, Settings > Appearance), **Reduce Transparency** (backgrounds should be *opaque* — `accessibilityReduceTransparency` env), **Increase Contrast** (black/white elements + contrasting border), **Reduce Motion** (less intensity, no elastic) — treat these as states that *win* over your slider-position design. Standard system components adapt automatically; custom glass must handle all five+ states itself.
5. **2026 platform additions:** better diffusion of busy content + darker edge + brighter speculars (existing apps get it without recompiling) · uniform toolbar when content scrolls under (scroll-edge effect APIs) · iPhone Duo foldable: size classes, safe areas, flexible layouts — no fixed widths/orientation assumptions · layered Icon Composer icons (let the system mask/blur/reflection — don't bake gloss) · generative-AI guidance: let users refine results, give feedback during creation, choose model type.

### Container queries (components that adapt to their slot, not the viewport)

A media query only knows the viewport — the same card looks broken in a 300 px sidebar and a 1200 px grid unless you write `.sidebar .card` overrides that kill reuse. `@container` resolves against the element's **actual available space**: correct through every refactor, CMS slot, and design-system reuse. Baseline since 2023 (Chrome/Edge 105+, FF 110+, Safari 16; **style queries now in all engines** — FF 130+ closed the gap, Jun 2026).

1. **The division of labor (both, permanently):** **@media** = page-level skeleton (grid columns, sidebar show/hide), user/device conditions (dark mode, reduced motion, hover/pointer, print) — things *not knowable from a box* · **@container** = everything inside components (cards, widgets, nav within a panel, resizable dashboard tiles) · **JS ResizeObserver** = legitimate niche (reads layout + writes styles = one-frame cost + teardown; but it's the only option when the *container itself* is what changes, e.g. 3D viewers reacting to drawer width).
2. **Setup rules:** `container-type: inline-size` is the default for ~95% of cases (width only, height flows from content) · `container-type: size` needs an **explicit height** or the box collapses to zero (fixed-dimension panels only) · **always `container-name`** — unnamed nested queries resolve against the *nearest ancestor container*, which may not be the one you meant · cqi units outside any container fall back to the small viewport (audit page shells — a top-level `main { container-type: inline-size }` saves you).
3. **Scope tightly or pay:** each container forces layout resolution before its queries evaluate — `container-type` on large page regions creates recalculation cascades on resize. **Container per component, not per page region**; don't wrap every element (a few nesting levels fine, 5+ = overhead). Pair long grids with `content-visibility: auto`. Container query units (`cqi/cqw/...`) are cheap (style-computation time, no extra layout pass) — use freely for fluid type inside components (`font-size: 3cqi` kills typography breakpoints in cards/testimonials).
4. **The layered pattern:** unconditional narrow layout as the baseline (an engine with no @container support renders it correctly — correct result, not broken) → `@container` refines per instance → `@media` refines per environment. Adopt **range syntax** (`width < 48rem` — no off-by-one seam; note: bare `width`, not `min-width`, inside @container). "Switching to a container query changed nothing" = no ancestor declared `container-type` — **the viewport is not a fallback container**. Email: neither (patchy support — stick to hybrid tables).

### Typography system (scale, variable fonts, loading)

1. **Scale:** one family handles everything if it has weights+widths (Inter, Geist, IBM Plex Sans); two families max — **pair across skeletons** (serif↔sans, geometric↔humanist; never Inter next to Roboto — same skeleton = mud; contrast skeleton, agree tone). Sizes from a **modular scale**: base 16 px × ratio — 1.2 minor third (tight) · **1.25 major third (all-purpose)** · 1.333 perfect fourth · 1.5–1.618 dramatic/editorial. Fluid via `clamp(min, rem + vw, max)` — keep the `rem` term so user zoom still works (vw-only breaks accessibility).
2. **The three reads that matter more than size:** **line height** — body 1.5–1.7 (longer lines need more), headings 1.1–1.3, UI labels/buttons 1–1.2 · **measure** — 45–75 chars/line, ~66 ideal, `max-width: 66ch` (self-adjusting) · paragraph spacing over first-line indents on web. Zoom 200% must keep hierarchy readable; read a paragraph at 16/18/20 px (some variable fonts thin out at small optical sizes).
3. **Variable fonts:** one file replaces 4+ static weights (~97 KB full WOFF2 vs 160 KB+ of statics) and unlocks precise weights (550, 680). Axes: `wght` (90% of the value), `wdth`, `opsz` (thin strokes at display, sturdy at 12 px), `ital/slnt`. Declare the **range in `@font-face`** (`font-weight: 100 900` — a single value = faux-bold smearing) · registered axes via standard properties (browsers optimize them better than `font-variation-settings`) · `font-weight: clamp()` isn't universally accepted yet — use `@property`-registered custom props + `font-variation-settings` · **test your exact axis values on real devices** (bugs live at non-standard values — stick to round numbers) · start single-axis (weight) before adding width/optical. **Don't ship static+variable together** (audit network tab — theme + perf plugin double-loading is common).
4. **Loading (2026 default):** **self-host** (Google Fonts CDN adds DNS+connection; it may also split variable files behind your back) · `font-display: swap` · **preload only the above-the-fold face** (one, not four families) · subset aggressively (glyphhanger/fonttools — Latin-only pages shouldn't ship Cyrillic) · **WOFF2 only** · match fallback metrics with `size-adjust`/`ascent-override`/`descent-override` (fontaine generates them) to kill CLS on swap. Wins: 200–400 ms LCP improvements reported from self-hosted variable + preload. Verify: one font file in Network, LCP/CLS before-after, field CWV over 28 days.

### Empty states (four kinds — never one boolean)

**Classify every empty screen first** — a single `isEmpty` prop guarantees the wrong message: **First-use** (activation surface: teach + path) · **No-results/filtered** (recovery: surface the filter state, one-click reset — *never* auto-clear the user's query) · **User-cleared/completed** (reward: inbox zero feels earned — no CTA nagging) · **Error-adjacent** (the lie: API failed/permission revoked rendered as "empty" — always a distinct variant, or trust dies).

1. **Anatomy (first-use):** small visual anchor (ghost row / preview of the *populated* state — never a mascot shrugging) · headline **3–6 words naming the noun** ("No invoices," not "No items") · 1–2 sentence support (**describe the destination**: "Reports let you share dashboards as weekly PDFs" > "No reports yet") · **one** primary action whose **verb matches the headline** ("Add client," not "Get started") · one secondary escape (import / sample / doc) as a text link, never a second equal button.
2. **Highest-ROI moves:** **ghost row** (low-opacity preview of a real row with inline CTA; `aria-hidden`, first-action lifts often 15–30%) · **sample data by button, not auto-seeded** (side-effect products — CRM, billing — must never fake data; visible marker + one-click wipe) · guided first creation (2–3 questions → starter object) · filtered empty names the exact filters hiding results.
3. **Engineering states:** `idle → loading → loaded-empty → data` — **only loaded-empty renders the empty state** (the 200 ms flash of "No projects yet" makes users click a CTA that then vanishes) · debounce transitions into empty while typing · reserve vertical space (no jump) · skeletons while fetching, empty only after resolve.
4. **A11y:** real `<h2>/<h3>` in heading order (not styled div) · `role="status"`/`aria-live="polite"` **only when it appears from a user action** (not initial load — double announcement) · decorative illustration `alt=""`/`aria-hidden` · ghost rows don't rely on low-opacity grey alone (contrast) · CTA keyboard-reachable with visible focus.
5. **Copy rules:** no apologies ("Oops!") · no untranslatable metaphors · one sentence value + one sentence how (three paragraphs = confession your product isn't obvious) · blocked states **name the person/process** ("Request access from Maria Lopez," never "Contact your administrator"). Audit: list all empty screens → classify → mark the ones with no clear next action → rewrite copy *before* commissioning illustrations. Instrument: primary CTA click-through (below screen-exit rate = wrong CTA; well-designed first-use lands ~30–40%).

### Gestalt grouping (the spacing system users feel but can't name)

Eye-tracking shows users scan by visual grouping, reading a fraction of the text — grouping *is* the layout.

1. **The core five for UI:** **Proximity** (space within a group < space between groups; the most-used principle — label-to-input gap ~4–8 px vs field-to-field ~16–24 px; *more potent than similarity or color* — labels drifted from inputs = misreads) · **Similarity** (same function = same style; primary buttons one look; similarity works in reverse too — dissimilar styling can signal different function better than labels; never color-alone — pair shape/size/color) · **Common region** (border/tinted panel = literal boundary; stronger than proximity — cards, widgets, pricing tiers; when neighbors must sit close, use regions instead of endless whitespace) · **Continuity** (eye follows smooth lines — steppers, breadcrumbs, aligned columns; break the line = "the process broke"; a decorative connector can imply *mandatory* progression — label optional steps + ordered-list markup) · **Figure-ground** (active element distinct: overlay dim, shadow, blur — test at multiple brightness).
2. **Motion & interaction:** **Common fate** (same direction/speed = one group — dropdown items sliding together, accordion arrows all pointing down; disagreeing motion feels subtly off) · connectedness (underlined active tab beats color-only — the visual link ties tab to content).
3. **Common failures (audit list):** equal spacing across distinct groups (everything reads as one blob) · tight spacing around independent actions (separate ops look like one) · mixed button styles for same-level actions (kills primary/secondary read) · borders on everything (remove a border — if grouping holds, you didn't need it) · inconsistent stepper shapes/colors (sequence must *look* sequential) · reflow that separates a label from its field (keep pair in one container).
4. **Design-system encoding:** proximity first, containers deliberately, borders last · squint test: do groups still read? · grayscale check for color-coded status · **source order = visual order = focus order** · test for grouping: isolate *one* cue (spacing vs color vs boundary), show participants, ask what groups they see and what order they'd act — **before** explaining your intent. First-click failures on elements that were spatially closer to a label = Gestalt problem, not content.

### Adaptive layout (window size classes, panes, hinges)

**Size classes are windows, not devices** — no `isTablet` logic: the class is the *available window* and can change mid-session (rotation, split-screen, fold/unfold). Width classes: **Compact <600 dp** (phone portrait) · **Medium 600–840** (phone landscape, small-tablet portrait) · **Expanded 840–1200** (tablet landscape, unfolded inner) · Large 1200–1600 · XL ≥1600; height classes (Compact <480, Medium 480–900, Expanded ≥900) — **width usually matters more (scroll covers height), but landscape phones are Medium-width/Compact-height**: row heights must adapt or content crushes vertically.

1. **Canonical patterns (Material 3 Adaptive):** **ListDetailPaneScaffold** — one pane on Compact/Medium (detail covers list, back returns with predictive-back motion), side-by-side on Expanded, **scroll position survives layout change**; give it a `detailPlaceholder` for "nothing selected" · **SupportingPaneScaffold** for the awkward Medium zone (main + narrow 240–360 dp supporting pane; collapses to drawer/bottom sheet when tight) · **NavigationSuiteScaffold** — bottom bar (Compact) → rail (Medium) → persistent drawer (Expanded), overridable per context (a near-square unfolded foldable may want Compact nav even at Medium width) · optimize for Expanded first, then specialize Medium, Compact is the base.
2. **Foldables — posture, not just size:** `FoldingFeature` = state (FLAT/HALF_OPENED), orientation, `bounds`, `isSeparating` — **never assume hinge position** (Fold center vs Duo wide gap): read bounds and compute the keep-out zone · **never render interactive content across the hinge** (1–4 px physical gap) — split at it: book posture = panes beside the hinge, tabletop = content above/controls below (video player pattern) · unfold ≠ scale-up: **add information** (cover card list → list+detail panes) · configuration changes recreate activities by default — hold state in ViewModel/`onSaveInstanceState` so adaptive transitions retain continuity.
3. **Responsive ≠ adaptive:** responsive reacts to resize (recomposition/listeners automatic with size classes); adaptive also handles posture, density, font scale · test at every class boundary width (600/840/1200) plus split-screen and folded states · breakpoint tuning is legitimate when device reality disagrees (case: lowering Medium 600→500 dp so Pixel Fold's 585 dp inner display gets two columns) — but document the deviation.
4. **Web equivalents:** container queries for component-level adaptation (see workflow), `100dvh`/safe-area for mobile browser chrome, breakpoint *behavior* tests (what changes at each class) not just pixel snapshots.

### Data tables (scanning, scale, semantics)

A table's job is **scanability**: compared columns adjacent, related metrics grouped, place-keeping aids (zebra, hover, sticky header, frozen ID column) so eyes don't lose the row.

1. **Interaction contract:** sort on click with a **visible arrow**; multi-column sort shows priority numbers ("status ①, date ②") · **sorting must survive pagination** (sorting page 1 of 40 isn't sorting) — client-side only when the full set is in the browser; paginate from server = server-side sort (the client-side-sort-on-one-page mistake "looks correct until someone checks") · active filters = **removable chips above the table**, never hidden behind a panel · real-time filtering or single confirm — never a reload/separate search screen · selection **keyed by id** with a visible count (surviving page change is the #1 table bug) · column control past ~8 columns (roles read different subsets); right-align numbers, left-align text, **`font-variant-numeric: tabular-nums`** · density = setting: operational 32–36 px rows, listing 48–56 (toggle beats picking) · pagination as default (orientation: "I was on page 4"); infinite scroll fails tables (users must return to seen data) · responsive: card-collapse or priority columns (essential/important/secondary) below ~768.
2. **Scale ladder:** <100 rows anything works (client sort/filter) · **~1,000+ → virtualize** (DOM node count is the bottleneck before data; 50k rows ≈ 50-row cost) — but virtualization breaks find-in-page, keyboard nav, and scrollbar truth: use for read-only tables where precise navigation isn't needed; variable heights need height map + binary search + **anchor preservation** (measured-vs-estimated correction or the list jumps) · row keys from **durable record IDs, never array index** (sort/filter churns indices → cell state destroyed mid-edit) · past that → server sort/filter/paginate with **URL carrying the state** (sorted view = shareable link) · inline edit: decide what happens when the row scrolls out (commit/cancel/pin the editing row) · pinning is 2-D: left-pinned ≤200–300 px (identity), right ≤100–150 (actions), unpin if pins >60% of grid width; one shared row model across pinned regions (separate windows = 1 px drift + broken hover).
3. **A11y (the div-grid trap):** a table is `<table>` with `<caption>`, `<th scope>` — that's what lets SRs announce "column 3 of 7, Status"; **ARIA grid roles only when native is impossible** (fully virtualized custom grid) · sort headers = buttons with "Sort by name ascending" labels + `aria-sort` · live region announces "sorted by date, descending" / "showing 12 of 240 rows" · never color-alone for state · keyboard: focus crossing the render boundary must scroll+render the new window *before* applying focus · **test core tasks with a screen reader, eyes closed** — if you can't complete them, the work isn't done.

### Platform navigation (tabs, rails, drawers — separate component sets)

Cross-pollination is the "feels off" complaint nobody can localize: hamburger menus on iOS, FABs on iOS, tab-only nav on Android without back-gesture handling. **Build them as separate component sets, never copy-paste.**

1. **The decision matrix:** **3–5 top-level sections → bottom tab/nav bar on both platforms** (both converged here for phones) · **tabs at any level for peer views** ("Upcoming/Completed" = tabs or segmented control, not new top-level destinations) · **stack + back for drilling into detail** · **drawer/More for rare destinations only** — Material's nav drawer is **being deprecated in M3 Expressive** (points to expanded navigation rail); legacy guidance "5+ destinations → drawer" is out of date for top-level nav · **rail on tablets/landscape** (Material) vs persistent drawer at ≥1240 dp · HIG: tab bar **visible as users move between sections** (hiding it makes people forget where they are), short single-word labels, **no overflow-tab sprawl** (iOS folds extras into More — a sign your IA is too wide), **navigation not actions**.
2. **Platform specifics:** iOS — 2–5 destinations, 10 pt labels, primary action **top-right** (text/icon), settings/profile last; iOS 26 Liquid Glass tab bar **shrinks on scroll, expands on scroll-up** (glass = functional layer over content, sparingly on custom controls; validate contrast over dynamic backgrounds, treat Reduce Transparency as first-class) · Android — 3–5 destinations icon+label, **FAB = one primary action only**, bottom-right; **system back is outside your app** (edge swipe/hardware, crosses apps) — mishandled back = instantly noticeable quality failure; edge-to-edge (target SDK 35/Android 15): backgrounds run under bars, **buttons/text fields/list-ends must not** (insets) · thumb reach: primary actions pinned low (appointment CTA pattern) · 48×48 dp targets, 8 dp apart.
3. **IA hygiene:** unrelated destinations grouped, frequent first (drawer ordering if you still use one) · avoid pairing a drawer with bottom nav as *competing* primary nav (Material caution) · one pattern per level: top-level = bar/rail, secondary = drawer/More, views-of-same-content = tabs, hierarchy = stack · verify each platform's current guidance page yearly — these components change every release cycle.
4. **Audit checklist:** both platforms have *their own* nav component sets in the library? back works everywhere (incl. predictive-back preview)? safe-area/inset respected on both? tab counts ≤5 with no More-fold? FAB absent on iOS? labels single-word? glass/tab-bar contrast tested over worst-case content?

### Iconography (size scale, naming, contrast)

One grid, four sizes, one stroke weight — consistency beats shape genius.

1. **Size scale (24 px grid = Material/Lucide/Tabler standard):** **16** dense rows/inline badges beside 12–14 px text · **20** buttons/nav with 14–16 px labels, form fields · **24** default UI icon, icon-only buttons, mobile nav · **32** feature lists/empty states/cards · **48+** hero/illustration · match the icon to adjacent text (20 beside 14–16 px; 24 starts dominating) · **use a set's small-size cutouts** when provided (Heroicons 16/20 solids are *drawn* for those sizes — scaling 24 down muddies them) · never mix sets with different default strokes at the same size (Lucide/Tabler 2 px @24, Heroicons outline 1.5 px).
2. **Accessibility contract:** icon-only button → **`aria-label` on the button describing the *action*** ("Close dialog," never "X"/"Magnifying glass") + **`aria-hidden="true"` on the SVG** (don't name both — duplicate announcements) · standalone meaningful icon → `role="img"` + `aria-label` (or `<title>` first-child / `aria-labelledby` with unique id — `useId()` in React; all three produce the same name in Chromium) · decorative → silent `aria-hidden` (never on focusable content) · **label-in-name (2.5.3)**: visible text must appear inside the aria-label ("Save" + "Save draft" ✓, "Save" + "Store file" ✗) · **toggle**: fixed label + `aria-pressed` state (don't change the label *and* set pressed — double announcement) · **contrast 1.4.11: 3:1 icon-vs-background** (aim 4.5:1 below 20 px) · **target size: 2.5.8 = 24×24 CSS px minimum (AA)** with spacing exception (16 px button + 8 px gap passes; two touching 16 px fail — padding fixes it), 44×44 is AAA/iOS HIG (Apple 44 pt control, Android 48 dp) · visible `:focus-visible` outline · inline SVG in `<img>`: put alt on the `<img>`, don't rely on internal `<title>`; external SVG won't inherit `currentColor` — inline paths or real `<symbol>` if theming matters · never build a button from `tabindex=0` + click on `<path>`.
3. **Verification loop:** DevTools → Elements → Accessibility pane (name+role of each icon control) → axe (then *look past it* — it passed the bare SVG once the label existed) → keyboard-only pass (focus visible, Enter/Space) · reduced-motion applies to icon animations too.

### Data visualization (chart choice, palette semantics, honest scales)

**Encoding precision rank (Cleveland–McGill):** position on a common scale > position unaligned > length > angle/slope > area > color saturation > **color hue (worst for quantities)**. Load-bearing numeric comparison → bar/dot/line, never pie/heatmap.

1. **Chart selection by question:** categorical one metric → **sorted horizontal bar** (sort by value, never alphabetical — alphabetical conveys nothing) · many categories where bar length is noise → dot plot · parts of whole → 100% stacked with labels (donut n≤5 with center total; pie only n≤3) · **>5–6 segments per bar → treemap or small multiples** · two numerics → scatter (line only if x is ordered) · trend → line (continuous time) · distribution → histogram/box/violin (**never bar for continuous**) · relationship/dense → scatter/bubble/heatmap · comparison across a dimension (8 regions, 12 months) → **small multiples**: consistent axes + chart type across panels, one varying title + per-panel subtitle, 3–6 columns, sorted meaningfully · one sentence test: write *question + visual answer* together — an "and" means two views.
2. **Palette discipline (color is a data channel, not a finish):** **categorical** = distinct hues, no implied order, **cap at ~7** (beyond: group "Other", patterns, or direct labels) · **sequential** = one hue, **monotonic lightness** (viridis/cividis/magma — perceptually uniform, CVD-safe; **never rainbow/jet** for ordered data — lightness peaks at yellow, fabricates boundaries) · **diverging** = two hues through a **genuinely neutral** midpoint with a *semantic* zero (profit/loss, ±baseline) — not for "low→high" (that's sequential) · 8% of men are red-green colorblind: never red/green as the only signal · **greyscale test**: convert to grey — if it collapses, hue was doing everything → add a second channel (label/shape/pattern) · **no color reuse across variables** on one screen (same blue = "approved" in panel A and "West" in panel B = invented relationship) · direct labels > legends (one saccade vs read-look-match-return); emphasis over enumeration (color the one series that matters, gray the context).
3. **Honest scales:** **bar charts start at zero** (length only means something from zero; truncated axis manufactures drama: 100→106 looks flat at 0, explosive at 99) · line charts may truncate *if the departure is declared* (USWDS: note it) · log scales hide magnitude — only for multi-order-of-magnitude growth with prominent axis labels · dual y-axes almost always misleading (scale ranges are arbitrary) → separate aligned panels or index to common scale · every non-data element (grid, 3D, borders, gradients) must justify itself: 3D on 2D data distorts proportions · chart-type/axis-type mismatch: line on unordered categories implies a sequence that doesn't exist; bars with gaps hide real spacing.
4. **Domain traps:** choropleth — area competes with hue and wins (large sparse regions dominate) · heatmaps imply smooth gradients the data can't support (worse as n shrinks) · Sankey asks readers to judge angle/area — fine for movement-between-categories when nothing else shows it, avoid as explanatory default · animated dashboards lose to small multiples (adjacent-panel comparison beats timeline comparison).

### Search interfaces (query, facets, zero results as recovery)

**Autocomplete is intent shaping, not typing assistance** — users need to discover your vocabulary exists. Only ~1/5 of sites implement the full pattern correctly (Baymard).

1. **Query & suggestions:** **4–8 suggestions** sweet spot · show **result counts** on suggestions ("blue shoes (234)") so users know if a direction is productive *before* committing · **every suggestion must return ≥1 result** — suggesting "Luxury Italian leather sofa" into zero results is a betrayal of trust · placeholder text states the scope ("Search by product, brand, or condition") · **multi-constraint queries decompose into chips** above results (Macy's: "blue shirt" → color filter applied *and visible*, tap one off) · exact ID/part-number match resolves to the record above the list with a way back to broader results · ARIA combobox pattern: focus stays in the box, ↓ into suggestions, Enter accepts, Esc closes · debounce ~300 ms, cancel in-flight requests on query change.
2. **Filters & facets:** **AND across facets, OR within** · order by decision priority (the facet that eliminates the most junk goes first) · **counts on every value, updated live** · gray out (don't hide) zero-count values — hiding mid-session looks like a broken filter; never show a value that returns zero in autocomplete contexts · progressive disclosure: top 4–6 values + "Show all", most-used filters first, least effort (Size > Category > Color > Price…) · **active filters as chips with one-click remove** + prominent "Clear all" + visible sort order (filters silently on days later = confusing results) · **URL carries state** — back button returns to the previous *filtered* state, share reproduces it (the most neglected detail in filter UX) · mobile: bottom sheet "Show X results" pattern · warn before dead-ends: "These filters return 0 products — remove one to see 12" · facets are a **map, not a menu**: a Customer facet with half-null fields quietly hides half your data.
3. **Zero results = recovery screen, not an apology:** repeat the query *and where it searched* ("No invoices matching INV-42 in Acme account") · active filter chips with one-click remove + **"Remove 'Linen' to see 12 results"** (single most-likely fix) · widen the search area · suggest related categories/alternative queries/personalized items + **route to a human** (spelling suggestions only when confident — a wrong "Did you mean" is worse than none) · diagnose the cause first: doesn't exist / not indexed yet ("updating…" note) / **different words** (synonyms from search logs) / filter-combination can't connect (56% of sites fail combined-filter searches per Baymard 2026) / wrong area / forgotten filter · **over-filtering vs bad-indexing are different problems** — segment zero-results by filter-active.
4. **Metrics:** **zero-results rate >5% = problem** (target <3% on filtered pages; >10% = filter logic creating dead ends) · **null query** (typed then cleared) → autocomplete problems · **re-query within 30 s** → first search missed intent · **refinement rate >40–50%** → ranking can't do the job alone · **high-result-no-click queries are worse than zero** (400 results, no engagement = buried or absent, dashboard looks healthy) · cursor-based pagination for changing result sets; approximate counts ("10,000+") fine when expensive.

## Checklists

- [ ] All 8 component states designed (each gets its own visual-regression snapshot)
- [ ] One primary CTA per viewport; label = verb + object
- [ ] Contrast APCA-verified in both themes; status = color + icon + label
- [ ] Real content: long names, 0 items, 999 items, error strings
- [ ] Empty states have a next action
- [ ] Errors inline + announced; data preserved
- [ ] Focus order and skip paths documented; targets ≥24×24 CSS px (44+ preferred)
- [ ] Responsive 320 px → desktop, no horizontal scroll
- [ ] Dark theme verified; tokens only (no raw hex/px)
- [ ] Reduced-motion variant specified

## Metrics

| Pattern | Evidence |
|---|---|
| Endowed progress | 34% vs 19% completion |
| Peak-end recall | r ≈ 0.581 |
| Von Restorff isolation | 15–40% lift |
| Visible nav vs hamburger | +106% task time for hamburger |
| Carousel vs static hero | 40.53% vs 2.06% CTR |
| Ratings | +0.12 stars; negatives −86% weight |
| Loading tolerance | 2.29–2.82 s |
| Progressive disclosure | +80% task completion |
| Token adoption / real pipeline | 84% / only ~40% (2026) |
| Home pages with WCAG violations | 94.8% |

## Anti-patterns

- Spinners with no context after ~1 s; fake progress bars.
- Modals for reversible confirmations (use Undo).
- Carousels for hero; accordions past 8 items.
- Color-only status; placeholder-as-label; icon-only without accessible name.
- Primitive tokens on interactive elements; parallel "design-only" component library.
- Governance by committee with no named owner; a11y as a separate gate from token lint.
- "Clever" opaque labels ("From the Garden") when plain words work.

## Gotchas

- A token lint that doesn't fail CI is a Slack reminder, not a rule.
- Style queries check ancestors' custom properties — register with `@property` for predictable resolution.
- Figma variables ≠ full DTCG: composites (typography/shadow) have no variable type; an agent reading the Figma file sees a narrower slice than one reading the JSON.
- Renaming a prop is a breaking change to whatever calls it — version like a public SDK.

## Resources

- NN/g UX writing FAQs (voice/tone, AI limits): https://www.nngroup.com/articles/ux-writing-faqs/
- NN/g error-message guidelines: https://www.nngroup.com/articles/error-message-guidelines/
- Apple HIG Writing: https://developer.apple.com/design/human-interface-guidelines/writing
- GOV.UK content design system (plain-English errors): https://design-system.service.gov.uk/
- Baymard inline-validation research: https://baymard.com/blog/inline-validation
- WCAG 3.3.1 Error Identification: https://www.w3.org/WAI/WCAG22/Understanding/error-identification.html
- W3C Design Tokens (DTCG): https://www.w3.org/community/design-tokens/ · Style Dictionary: https://styledictionary.com
- ARIA Authoring Practices (APG) keyboard patterns: https://www.w3.org/WAI/ARIA/apg/patterns/
- Focus management guide: https://accessibility.build/guides/focus-management · Live regions (WAI-ARIA): https://www.w3.org/WAI/ARIA/apg/practices/live-regions/
- Inert/native dialog: https://developer.mozilla.org/en-US/docs/Web/HTML/Reference/Elements/dialog
- Material dark theme (15.8:1 rule, elevation): https://m2.material.io/design/color/dark-theme.html · Material 3 color roles: https://m3.material.io/styles/color
- APCA (WCAG 3 contrast model): https://www.w3.org/TR/wcag-3-0/ · OKLCH: https://oklch.com
- NN/g menu design checklist: https://www.nngroup.com/articles/menu-design/ · NN/g information architecture: https://www.nngroup.com/articles/information-architecture-principles/
- BreadcrumbList schema: https://schema.org/BreadcrumbList
- Figma tokens guide: https://www.figma.com/resource-library/how-to-use-design-tokens-in-figma/ · DTCG spec: https://www.designtokens.org · Tokens Studio: https://tokens.studio
- GOV.UK error message pattern: https://design-system.service.gov.uk/patterns/validation-errors/ · NN/g form design: https://www.nngroup.com/articles/forms-design-guidelines/
- HIG Materials: https://developer.apple.com/design/human-interface-guidelines/materials · Adopting Liquid Glass: https://developer.apple.com/videos/play/wwdc2025/219/
- MDN container queries: https://developer.mozilla.org/en-US/docs/Web/CSS/CSS_containment/Container_queries · web.dev container queries: https://web.dev/learn/design/container-queries
- Utopia (fluid type scales): https://utopia.fyi · web.dev fonts: https://web.dev/articles/variable-fonts
- NN/g empty states: https://www.nngroup.com/articles/empty-state-interface-design/ · Adam Silver, Form Design Patterns: https://formdesignpatterns.com
- NN/g Gestalt: https://www.nngroup.com/articles/gestalt-principles/ · Wertheimer, laws of grouping (1923)
- Window size classes: https://developer.android.com/develop/ui/views/layout/use-window-size-classes · M3 adaptive: https://m3.material.io/foundations/adaptive
- WAI-ARIA grid pattern: https://www.w3.org/WAI/ARIA/apg/patterns/grid/ · TanStack Table: https://tanstack.com/table
- HIG Tab bars: https://developer.apple.com/design/human-interface-guidelines/tab-bars · Material navigation: https://m3.material.io/foundations/adaptive
- WAI-ARIA icon naming: https://www.w3.org/WAI/ARIA/apg/patterns/ · SVG accessibility mappings: https://www.w3.org/TR/svg-aam-1.1/
- USWDS data viz: https://designsystem.digital.gov/data-visualization/ · ColorBrewer: https://colorbrewer2.org/
- ARIA combobox pattern: https://www.w3.org/WAI/ARIA/apg/patterns/combobox/ · Baymard search: https://baymard.com/blog/site-search

## Deep reference (`docs/liquid-glass-design-guide.md`)

Search: `cards`, `dropdown`, `accordion`, `snackbar`, `skeleton`, `badge`, `tooltip`, `measure`, `APCA`, `OKLCH`, `empty state`, `wizard`, `token`, `design system`.
Blocks: Parts 1–140 (fundamentals), 141–293 (behavior/content), 372–431 (components).
