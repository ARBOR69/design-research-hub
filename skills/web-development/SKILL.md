---
name: web-development
description: "Load when building, reviewing, or optimizing websites and web apps — Core Web Vitals, CSS architecture and Baseline features, accessibility, APIs, PWAs, forms, or frontend quality gates. Use when the task mentions performance, LCP/INP/CLS, layout, CSS, or shipping frontend code."
license: MIT
metadata:
  version: "2.0"
  corpus: "liquid-glass-design-guide Parts 1-487"
---

# Web Development Skill

Distilled from the Liquid Glass Design Guide (597 parts, ~3,899 sources) + 2026 platform research. Deep-reference the corpus via the map at the end.

## Principles

1. **Core Web Vitals are judged at p75 on field data, not your laptop.** Good = LCP ≤2.5 s, INP ≤200 ms, CLS ≤0.1 (poor >4 s / >500 ms / >0.25), each at the **75th percentile** of CrUX's rolling **28-day** window, assessed separately for mobile and desktop. Lighthouse is a debugging tool — Google ranks on CrUX field data only. (Sept 2026 CrUX dataset: 55.9% of origins pass all three; LCP 68.3%, INP 85.4%, CLS 81.7% — INP is now the hardest for the field at large.)
2. **Fix each vitals metric by its mechanism:**
   - **LCP** — put the hero in initial HTML as a real `<img>`, `fetchpriority="high"`, *never* lazy-load it; cut TTFB (CDN, `s-maxage=60, stale-while-revalidate=300` for HTML, `max-age=31536000, immutable` for fingerprinted assets, 103 Early Hints); eliminate render-blocking CSS/JS.
   - **INP** — it's input delay + processing + presentation on the *worst* interaction: split tasks >50 ms, paint the visual response first then `scheduler.yield()` the rest, defer third-party tags, keep DOM manageable, avoid style-write/layout-read alternation. Lighthouse can't measure INP (no real input) — use RUM attribution to find the top 3 slow interactions.
   - **CLS** — explicit `width`/`height` or `aspect-ratio` on every image/video/ad slot (the #1 fix), `font-display: optional` or metric-matched fallbacks (`size-adjust`, `ascent-override`), reserve `min-height` for late embeds, never inject above content except on user action. CLS uses 5-second session windows with 1-second gaps.
3. **CSS 2026 baseline — ship without fallbacks:** `:has()` (Widely Available Jun 2026), container size queries (WA Aug 2025), native nesting (WA Jun 2026), cascade layers, `oklch()`, `text-wrap`, `color-mix()`, `popover` (top-layer + light dismiss + Escape, free). **Newly Available, verify or guard:** container *style* queries (May 2026 — custom properties only, no `container-type` needed, default styles outside the query so it degrades additively), `@scope` (Mar 2026 — subtree isolation with `to` boundary), anchor positioning (Baseline Jan 2026 — `anchor-name`/`position-anchor`/`anchor()`/`position-try-fallbacks` auto-flip), scroll-driven animations (Baseline Oct 2026 — `animation-timeline: scroll()/view()`, compositor-thread), same-document View Transitions (Oct 2025). **Not yet everywhere:** cross-document view transitions (no Firefox; same-origin only). Use `@supports` for the guarded tier.
4. **Progressive enhancement in three layers:** content works without JS, styling enhances, behavior upgrades. URL-driven state (deep-linkable filters, pagination, tabs) is part of the contract.
5. **Semantic HTML first; ARIA only to fill real gaps** (first rule of ARIA — no role if a native element exists). Landmarks, accessible names, keyboard paths for every interactive. WCAG 2.2 AA floor: 4.5:1 text (3:1 large), 24×24 CSS px touch minimum, reflow at 320 px, 200% zoom — APCA for design-time contrast.
6. **CSS architecture:** cascade layers + `:where()` for zero-specificity defaults, `minmax(0,1fr)` in grids, explicit `z-index` with `transform` stacking contexts, flex `gap` over margins, `100dvh` over `100vh`, 3–5 content-derived breakpoints + container queries for component-local responsiveness, measure 45–75 characters, type x-height ≥49–52 px for reading surfaces.
7. **Forms are product:** inline errors next to fields, wizards 5–7 steps with per-step validation, `inputmode`/`enterkeyhint`/`type`/autocomplete on every mobile field, typed date input always accepted, visible labels (never placeholder-as-label), preserve input on failure, ~80% autocomplete success vs 19% unassisted.
8. **APIs follow boring conventions:** REST plural nouns (70.2%), opaque cursor pagination with `has_more`, idempotency keys (V4 UUID, 24 h window, 409 on in-flight), 429 with per-key limits + `docs_hint`, webhooks id-dedup + jittered backoff + DLQ, OAuth least-privilege with revocation, seven service-worker strategies (cache-first immutable / network-first HTML / SWR data…), never blanket-cache POSTs.
9. **Security hygiene:** no secrets in client bundles, sanitize rich text, CSRF on state-changing routes, 404/500 pages <15 KB with no stack traces.
10. **Motion budgets:** animate `transform`/`opacity` only; classify every animation decorative (CSS/WAAPI, 0 KB, compositor) vs functional (library may be justified); lazy-load animation libraries out of the critical bundle.

## Workflows

### Shipping a page
1. Draft content + semantic skeleton (no CSS/JS).
2. Define tokens (type, space, color, radius) — one source of truth.
3. Mobile-first layout; breakpoints only where content breaks; container queries for reusable cards.
4. Behavior via feature detection (`@supports`, capability over UA).
5. Vitals pass on a throttled mobile profile, then RUM p75 after deploy (expect 4–8 weeks for CrUX to roll over).
6. Only then polish motion (see motion-graphics skill).

### Diagnosing a vitals failure
Search Console (which URL group) → PageSpeed Insights field section (why, read real-user data first) → DevTools Performance trace of the actual interaction/element → fix mechanism → deploy → watch the 28-day window. Never trust a green Lighthouse alone: green-lab/poor-field usually means heavy interactions or post-load shifts.

### Reviewing a PR
Budget check → a11y pass (keyboard, SR, zoom 200%) → state-in-URL check → error/empty/loading states → form failure paths → analytics fire once → no raw values where tokens belong.

## Checklists

- [ ] LCP element server-rendered, `fetchpriority="high"`, not lazy
- [ ] CLS = 0: images sized, fonts metric-matched, late embeds have reserved space
- [ ] No single interaction >200 ms: long tasks split, third parties deferred
- [ ] Cache headers: immutable fingerprinted assets, SWR for HTML
- [ ] Every interactive works with keyboard; focus ring visible; targets ≥24×24 px (44+ preferred)
- [ ] All form errors inline, announced, input preserved
- [ ] Pagination/filters deep-linkable; back button safe
- [ ] 404/500 <15 KB; no stack traces in prod
- [ ] Webhooks: dedup key, jittered retry, DLQ visible
- [ ] Idempotency key on every money-moving POST
- [ ] Reduced-motion path verified, not deleted
- [ ] No hardcoded hex/px where a token exists

## Metrics

| Metric | Target |
|---|---|
| LCP / INP / CLS (p75 field) | ≤2.5 s / ≤200 ms / ≤0.1 |
| Page weight | ~2.6 MB ceiling, ≤170 KB critical JS |
| Fonts | ≤2 weights/family; `font-display` strategy set |
| Long tasks | <50 ms before yielding |
| Autocomplete success | design for ~80% vs 19% |
| Load More vs pagination | Load More >90% acceptance for feeds |
| Search response | <200 ms perceived; cmd-K palette ≥30 destinations |
| Setup to first commit | ~3 min with good scaffolding |

## Anti-patterns

- CSS-only "true refraction"/backdrop hacks (Paint Worklet can't read backdrop; SVG displacement Chromium-only).
- UA-string feature detection where capability detection exists.
- Polling where SSE/WebSocket is required for correctness.
- Blocking checkout behind account creation; hidden fees at final step.
- "Contact for quote" mystery pricing on transactional pages.
- Generic modal popups hiding context (inline expandable sections win).
- Animating layout properties (width/top/margin) in hot paths.
- Shipping style-query/anchor features unguarded to old browsers.

## Gotchas

- `animation` shorthand resets `animation-timeline` — declare longhands after it.
- Green Lighthouse + poor field INP: Lighthouse never clicks; profile real interactions via RUM.
- Good load CLS + poor field CLS: shifts come *after* load (infinite scroll, late ads) — CrUX watches the whole lifecycle.
- Container style queries check an *ancestor's* custom property (inherits down, not up) — wrap so the holder is above the styled subtree.

## Deep reference (`docs/liquid-glass-design-guide.md`)

Search: `frame budget`, `CLS`, `INP`, `service worker`, `progressive enhancement`, `idempotency`, `webhook`, `APCA`, `container quer`, `forms`, `404`, `measure`.
Blocks: Parts 1–140 (fundamentals), 372–431 (components/perf), 432–487 (engineering), 466–475 (API patterns).
