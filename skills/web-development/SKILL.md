---
name: web-development
description: Load when building, reviewing, or optimizing websites and web apps — performance, CSS architecture, accessibility, APIs, PWAs, forms, or frontend quality gates.
---

# Web Development Skill

Distilled from the Liquid Glass Design Guide (597 parts, ~3,899 sources). Deep-reference the corpus via the map at the end.

## Principles

1. **Set a performance budget before writing code.** ~2.6 MB page weight / ≤170 KB critical JS is the working ceiling; treat any regression as a bug, not a TODO. Images: AVIF → WebP → JPEG with `sizes` traps avoided; lazy-load below the fold; reserve space so CLS = 0.
2. **Progressive enhancement in three layers:** content works without JS, styling enhances it, behavior upgrades it. URL-driven state (deep-linkable filters, pagination, tabs) is part of the contract.
3. **Semantic HTML first; ARIA only to fill real gaps** (the "first rule of ARIA" — no role if a native element exists). Landmarks, label-before-name, keyboard paths verified for every interactive.
4. **CSS architecture:** cascade layers (`@layer`), `:where()` for zero-specificity defaults, `minmax(0,1fr)` in grids, explicit `z-index` with `transform` stacking contexts, OKLCH color, `:has()` for parent state. Contrast target APCA, not just 4.5:1.
5. **Layout robustness:** flex `gap` over margins, `100dvh` over `100vh`, 3–5 breakpoints derived from content, container queries for component-local responsiveness, type scale with x-height ≥49–52 px for reading surfaces, measure 45–75 characters.
6. **Forms are product:** inline errors next to fields, per-step validation in wizards of 5–7 steps max, autocomplete/inputmode on mobile, date pickers must accept typed input, visible labels, no placeholder-as-label.
7. **APIs follow boring conventions:** REST plural nouns (70.2%), kebab-case, opaque cursor pagination with `has_more`, idempotency keys (V4 UUID, 24h window, 409 on in-flight), 429 with per-key limits + `docs_hint`, webhooks with id-dedup + jittered backoff + DLQ, OAuth least-privilege with revocation links.
8. **Service worker = 7-strategy menu** (cache-first for immutable, network-first for HTML, stale-while-revalidate for data), Intersection Observer at ~600px, never blanket-cache POSTs.
9. **Accessibility floor:** WCAG four success criteria at 200% zoom and 320px reflow; keyboard on everything; visible focus; `prefers-reduced-motion` honored with `reduce ≠ none` (reduce means shorter/simpler, not static); color never the sole signal.
10. **Security hygiene in UI:** no secrets in client bundles, sanitize rich text, CSRF on state-changing routes, clear 404/500 pages (<15 KB), honest error messages that don't leak internals.

## Workflows

### Shipping a page
1. Draft content + semantic skeleton (no CSS/JS).
2. Define tokens (type, space, color, radius) — one source of truth.
3. Build layout at mobile width first; add breakpoints only where content breaks.
4. Add behavior with feature detection (capability over UA).
5. Run the checklist below; measure LCP/CLS/INP on a mid-tier phone profile.
6. Only then polish motion (see motion-graphics skill).

### Reviewing a PR
- Budget check → a11y pass (keyboard, SR, zoom) → state-in-URL check → error/empty/loading states → form failure paths → analytics events fire once.

## Checklists

- [ ] LCP element is server-rendered and preloaded; no hero image > budget
- [ ] CLS = 0 (images sized, fonts `font-display: swap` with metric-compatible fallback)
- [ ] Every interactive works with keyboard; focus ring visible
- [ ] All form errors inline, announced (`aria-live`), and preserve input
- [ ] Pagination/filters deep-linkable and back-button safe
- [ ] 404/500 under 15 KB; no stack traces in prod
- [ ] Webhooks: dedup key, retry with jitter, dead-letter visible
- [ ] Idempotency key on every money-moving POST
- [ ] Reduced-motion path verified, not deleted
- [ ] Third-party scripts capped; lazy-loaded; budget intact

## Metrics

| Metric | Target |
|---|---|
| Page weight | ~2.6 MB ceiling, ≤170 KB JS critical path |
| LCP / CLS / INP | <2.5 s / 0 / <200 ms |
| Fonts | ≤2 weights per family; swap strategy set |
| Autocomplete success | ~80% vs 19% unassisted (design for it) |
| Load-more vs pagination | Load More >90% acceptance for infinite feeds |
| Search response | <200 ms perceived, cmd-K palette available |
| Time-to-first-commit (dev setup) | ~3 min with good scaffolding |

## Anti-patterns

- CSS-only "true refraction"/backdrop hacks (Paint Worklet can't read backdrop; SVG displacement is Chromium-only).
- UA-string feature detection where capability detection exists.
- Polling where SSE/WebSocket is required for correctness.
- Blocking checkout behind account creation (guest checkout + autofill).
- "Contact for quote" mystery pricing on transactional pages.
- Hidden fees revealed at final step — the single biggest trust killer in checkout research.
- Generic modal popups hiding context (use inline expandable sections).

## Deep reference (`docs/liquid-glass-design-guide.md`)

Search: `frame budget`, `CLS`, `service worker`, `progressive enhancement`, `idempotency`, `webhook`, `APCA`, `container quer`, `APAR`, `forms`, `404`, `measur`.
Blocks: Parts 1–140 (fundamentals), 372–431 (components/perf), 432–487 (engineering), 466–475 (API patterns).
