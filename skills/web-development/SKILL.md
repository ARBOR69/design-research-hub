---
name: web-development
description: "Load when building, reviewing, or optimizing websites and web apps — Core Web Vitals, CSS architecture and Baseline features, accessibility, APIs, PWAs, forms, or frontend quality gates. Use when the task mentions performance, LCP/INP/CLS, layout, CSS, or shipping frontend code."
license: MIT
metadata:
  version: "3.6"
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

### Testing strategy (layer by risk)

1. **Unit** (Vitest): pure logic, transforms, validation — milliseconds, no DOM. **Component**: Testing Library in a *real browser* (Vitest browser mode / Playwright CT) — jsdom isn't a rendering engine. **E2E** (Playwright): 3–5 critical journeys only, against a **production build**, never the dev server.
2. Query by **role + name** (`getByRole('button', { name: /save/i })`), `userEvent` not `fireEvent` (models pointer/focus/disabled sequences), never `setTimeout` — `waitFor`/web-first assertions retry until true.
3. **MSW at the network boundary** — one handler set reused across Vitest, browser mode, Playwright, and the dev server. Mock the *service*, not your data-fetch hook; the cases that matter are 500 / empty / slow.
4. Wire two listeners into every E2E fixture: **hydration-mismatch warnings** and **`securitypolicyviolation` (CSP)** — they catch silent regressions units structurally cannot (Server Component streaming throws, serialization across the boundary).
5. **Flake = bug.** Measure fail-then-pass-without-change rate over 100 CI runs; anything above a few % means people re-run red builds instead of reading them. Quarantine has an owner + repair plan; find the 5 tests causing most flake — fix or delete. A trusted small suite beats a large distrusted one. **No coverage-% gates** — they reliably produce tests that execute code and assert nothing.
6. **Server Components:** push data access/authz/shape-transformation into plain async functions and unit-test those; a small **serialization test** at the boundary catches accidental `Date`/`Map`/function props; cover composed pages with Playwright.
7. A11y cuts across every stage: `eslint-plugin-jsx-a11y` at lint → axe at component → `@axe-core/playwright` at E2E → Lighthouse/Pa11y on preview. Role-based queries reveal missing names; they do **not** replace keyboard/AT checks.

### Security pass (OWASP Top 10:2025)

- **A01 Broken Access Control** (#1, now includes SSRF): deny-by-default, authorize at the data layer (row-level security), re-verify ownership inside every server action/mutation; allowlist outbound hosts and block private IP ranges.
- **A02 Misconfiguration** (found in 100% of tested apps): ship headers via middleware — **CSP nonce + `strict-dynamic`** (roll out `report-only` first; move inline handlers to `addEventListener`), `Strict-Transport-Security`, `X-Content-Type-Options: nosniff`, `Referrer-Policy: strict-origin-when-cross-origin`, `Permissions-Policy`, frame-ancestors. Every third-party tag is configuration someone must govern.
- **A03 Supply Chain** (fastest-growing category): committed lockfile, pinned deps, `npm audit` + dependency scanner gating merges; CI tokens are production credentials.
- **A05 Injection** (XSS lives here): parameterized queries only, schema-validate every boundary (Zod/Valibot), context-aware output encoding, **Trusted Types** for DOM sinks, DOMPurify (never regex) for accepted rich text, HttpOnly session cookies.
- **CSRF** (now under A01): framework token first (`{% csrf_token %}` etc.), **HMAC-signed** double-submit for stateless APIs (plain double-submit proves nothing about *session*), SameSite=Lax as depth not sole control, reject `Sec-Fetch-Site: cross-site` on state-changing endpoints.
- **A10 Exceptional Conditions** (new): fail closed, generic client message, detail logged server-side — stack traces never reach the user.

### React 19 / App Router production patterns

1. **Server by default, client islands deep.** Every App Router component is a Server Component unless `'use client'` — zero JS shipped, direct DB access. Push the client boundary down: a nav that renders links stays server; the dropdown that animates becomes the client leaf. Composition rule: Server wrapper passes **serializable** props/children into a Client leaf — never import a Server Component *inside* a client file.
2. **Reads vs writes:** Server Components render (read-only); **Server Actions** (`'use server'`) mutate — no API-route + fetch + loading-state dance. A plain `<form action={save}>` works **before hydration** (progressive enhancement), then upgrades to optimistic streaming via `useActionState`/`useFormStatus`/`useOptimistic`. Heavy domain logic lives in `lib/domain/*`, called by both.
3. **Caching mental model (four layers):** Request Memoization (per render tree — *not* per HTTP request; only dedupes `fetch`, wrap Prisma in `React.cache()`) · Data Cache · Full Route Cache · Router Cache. Since Next 15 the fetch default is **`no-store`** — declare caching explicitly (`cache: 'force-cache'`, `revalidate`, `unstable_cache` + `revalidateTag()`). With Cache Components: `'use cache'` + `cacheLife` for data/UI levels; fresh-per-request data gets `<Suspense>`, not `use cache`.
4. **Streaming architecture:** break the page into independent sections, each with its own `<Suspense>` boundary — out-of-order streaming renders fallbacks early instead of blocking on the slowest query. Measured RSC migrations: **−38% JS, LCP −24%, TTI −31%, −15% DB round-trips**.
5. **Error contract:** production Server errors surface as opaque digests — define typed error codes the client maps to user messages. `error.tsx` must be a Client Component and only catches its *subtree*, not the sibling layout.
6. **Static-first:** `generateStaticParams` pre-renders parametric routes (200 posts → 200 static HTML, <10 ms at the edge vs on-demand ISR); dynamic (cookie/header) pages cost ~24 ms on cold requests. Keep heavy visual CSS client-side; server owns the data layer.

### Server-state management (TanStack Query patterns)

1. **Keys are the contract.** A query key must contain *every* variable the fetcher uses (id, filters, locale, cursor) — a filter used in the function but missing from the key is the #1 source of stale-data bugs. Build **hierarchical key factories** (`todoKeys.all/lists()/list(filters)/detail(id)`) so components never hand-assemble arrays; invalidating `['todos']` then covers the family. Plain serializable values only — no secrets/PII in keys.
2. **staleTime vs gcTime:** staleTime = freshness (served from cache with *no* network while fresh; default **0** = refetch on every mount/focus/reconnect — most "refetches too much" complaints are fixed here, not by disabling refetch). gcTime = memory retention of *inactive* queries (default 5 min). Starting points: reference data ≥30 min · lists/dashboards 30 s–few min · live data 0 + `refetchInterval` · immutable versioned content `Infinity`.
3. **Mutations:** `onMutate → onError → onSettled` is the whole optimistic contract — cancel in-flight refetches → snapshot → write optimistic → restore on error → **always invalidate on settle** (server stays source of truth). Don't optimistically write when the server can reject for reasons the UI can't predict. After success: `setQueryData` if response is authoritative, else targeted `invalidateQueries` — never nuke the whole cache for a local write.
4. **Failure handling, three layers:** retry policy (`retry: (count, error) => error.status >= 500 && count < 3` — 404 will never succeed) · critical screen data → `throwOnError` + error boundary (one retry surface) · peripheral widgets → inline `isError` fallback · background refetch failures → global toast *only when cached data exists* (never blank a showing screen). **`queryFn` must throw on HTTP errors** (`fetch` doesn't reject on 404/500 — otherwise you cache the error body as data).
5. **SSR:** fresh `QueryClient` **per request** (a module-global one leaks data across users) → prefetch → dehydrate into HTML → hydrate client. `isPending` (no data yet) ≠ `isFetching` (request running, incl. background).
6. **Perf extras:** `select` for small derived slices · `placeholderData: keepPreviousData` for pagination · prefetch on intent (hover/route) with the *same key the destination uses* · `enabled: Boolean(id)` for dependent queries · measure with React DevTools Profiler before memoizing anything.

### Internationalization (i18n) pass

1. **App Router reality:** no built-in i18n config (that was Pages Router) — build with a dynamic `[lang]` segment, `proxy.ts` (renamed from middleware.ts in Next 16), `generateStaticParams` (prerenders **once per locale**), and `dynamicParams = false` to 404 unknown locales. Routing: sub-path (`localePrefix: 'as-needed'` keeps default clean) vs domain-level (stronger brand, more infra). Locale resolution order: path prefix → cookie (user's explicit choice **always wins**) → `Accept-Language` → default.
2. **Libraries:** **next-intl v4** for App Router (server-fetched translations = zero client hydration for static text, typed keys, ICU message syntax) · **react-i18next** for the classic stack (HttpBackend + LanguageDetector: query → cookie → localStorage → navigator → `<html lang>`, first supported match wins).
3. **Never hand-write plurals:** `Intl.PluralRules` / ICU `{count, plural, ...}` — English 2 forms, Chinese 1, **Arabic 6** (zero/one/two/few/many/other). Variable must be `count`. Format numbers/dates with `Intl.NumberFormat`/`DateTimeFormat` (en-IN groups 1,00,000 ≠ en-US 100,000 — qualify locales).
4. **RTL:** `dir` from `i18n.dir()` on the `<html>` element at language change; replace physical CSS with **logical properties** (`margin-inline-start`, `inset-inline`, `text-align: start`) — flex/grid flip automatically; mirror directional icons.
5. **hreflang alternates** in metadata (`alternates.languages`) for SEO; rich text with markup uses the `Trans` component, not `t()`.
6. **QA in the target locale:** raw keys on screen = JSON never loaded (check network/namespace/key) · RTL padding clipping · fallback leaking — these pass default-locale QA every time; session-replay in target locales catches them.

### Rendering strategy per region (2026)

The question is not "SSR or CSR?" — it's, **per region of each page: where does it render, what ships, when does it hydrate?**

1. **Pick per route from the content's answer to "who is it for, how often does it change?":** fully static same-for-everyone → SSG (ISR if build time hurts) · same-for-everyone but changes often → ISR with revalidation matched to staleness tolerance · personalized, SEO-irrelevant → CSR (SSR only if slow-device first paint hurts) · personalized + SEO-critical → **streaming SSR** · real-time → CSR/WebSocket.
2. **Streaming SSR (React 18+ `renderToPipeableStream`/`renderToReadableStream`):** flush the shell at `onShellReady` — TTFB decouples from the slowest query; Suspense boundaries stream as data resolves. Keep **independent fetches in separate boundaries** (siblings inside one boundary render sequentially after a suspend). Use `onAllReady` for crawlers/RSS/email. Edge runtimes = Node subset (no native/fs; tight CPU) — pair edge rendering with **edge-replicated data** (D1/Turso/Upstash/Neon replicas) or the render just adds a trip to origin (TTFB 30–80 ms at edge vs 200–600 ms centralized only helps if data is near too).
3. **Islands (Astro-style):** static HTML default, opt-in per-region hydration — `client:load` (critical) / `client:visible` (below fold) / `client:idle` / `client:media`. ~0 KB floor, any framework per island; **cross-island state is awkward** (no shared context — publish via CustomEvent/BroadcastChannel/URL). Over-marking everything `client:load` collapses back to monolithic hydration — the anti-pattern. A11y-critical controls (menu, dialog triggers) must not hydrate so late the visible UI precedes its behavior.
4. **RSC (Next App Router):** server components ship **zero client bytes** (Flight stream, not HTML/JSON) — add server components to grow Flight rows, not bundle. Directional rule: server → client OK, client → server only as children. Bundle floor = React runtime + Flight decoder, but it grows gently vs islands' per-island cost — the crossover is where interactivity interleaves heavily with server data.
5. **Not islands:** dense stateful apps (most regions live and coordinated) — that's application composition (monorepo/federation), not content-plus-controls. **Qwik resumability** (~1 KB loader, no hydration replay) targets interaction-latency-bound mobile.

### INP & performance budget (2026 playbook)

INP bands: **≤200 ms good · 200–500 needs improvement · >500 poor** (75th percentile). Root causes ranked: heavy event handlers/validation/DOM mutations in the handler, **third-party scripts** (45–60% of JS bytes), layout thrashing. Tasks >50 ms block input; >200 ms = INP problem candidate, >500 = confirmed.

1. **Diagnose:** lab TBT ≈ INP proxy (same fixes) → DevTools Performance Bottom-Up sorted by total (any third-party domain >5% of main thread = significant) + Coverage panel (<30% utilized = remove/lazy/replace) → field via CrUX (28-day window, 2–4 week lag) or RUM (hours). LoAF API (Chrome 123+) gives per-script attribution in long animation frames.
2. **Fix order with real numbers:** (a) **third-party round** — remove value-less tags, defer to interaction, facades (lite-youtube 3 KB vs 540 KB, chat loaders on hover; *not* for analytics/auth/A/B that must run early), Partytown/Zaraz for the essential-but-heavy → typically **−40 to −80 ms**; (b) **long-task round** — chunk to <50 ms with `scheduler.yield()` (prioritized continuation, Chrome 129+/FF since Aug 2025, Safari pending → `setTimeout(0)` fallback; yield every 40–50 ms of work, *not* per micro-op), Web Worker for non-DOM compute (watch structured-clone cost — transferable ArrayBuffers), event delegation instead of per-element listeners → **−30 to −60 ms**. Debounce does nothing for *click* handlers (discrete events — reduce work inside, not delay firing).
3. **Budget as a CI gate:** explicit limits (total JS, image weight, third-party request count/KB, main-thread blocking) in `budgets.json` wired to Lighthouse CI — a PR that blows the budget **fails the build** like a test. Set budgets slightly tighter than today so the only direction is better. Audit report that buys action: script × owner × cost × proposed action + business risk if unchanged.
4. **Guardrails:** keep script files <100 KB (evaluation long tasks), code-split routes/features, beacon on `visibilitychange` for unload interactions, measure every script as (main-thread ms × page views) ÷ business value — a 300 ms script on one landing page outranks a 90 ms global one only after that math.

### CSS anchor positioning + Popover API (drop the positioning library?)

**Anchor positioning hit Baseline (newly available) with Firefox 147, Jan 13 2026** — Chrome/Edge 125+, Safari 26, ~82% global coverage (Widely available ≈ July 2028). Popover API is Baseline since Jan 27, 2025. Together they replace Floating UI/Popper for most tethered UI — with zero JS, zero refs, no scroll listeners, no client component.

1. **The parity line:** `anchor-name: --x` on trigger + `position-anchor`/`position-area: top` on panel = `placement: 'top'` · `justify-self: anchor-center` = centering · `position-try-fallbacks: flip-block, flip-inline, --custom` = flip() decision tree (browser tries each until it fits) · `position-try-order: most-height` = pick the roomiest · `anchor-size(width)` = JS width measurement (select-menu classic) · `popovertarget` gives **implicit anchor** from the opener (Chrome 133+/FF147/Safari 26) — skip the named refs entirely. Top-layer promotion, light dismiss, Escape, auto-exclusive open — all from the attribute (WCAG-relevant behaviors with no CSS-only equivalent).
2. **Keep Floating UI when:** virtual elements (cursor-following context menus, text-selection toolbars, canvas/chart tooltips — no DOM node to name) · you're already on Radix/Headless UI/MUI (`@floating-ui/react` is mostly focus management/ARIA wiring — removing positioning saves nothing) · custom collision logic beyond declared fallbacks · aging browser fleet below the polyfill floor (`@oddbird/css-anchor-positioning`, ~8 KB but pre-1.0 and runtime-parses your CSS).
3. **Gotchas:** anchor must be **visible** (`display: none` → panel binds nearest positioned ancestor) · shared `anchor-name` → binds the **last in source order** (a `.map()` tethers every popover to the final row — use `anchor-scope`) · `position-visibility: anchors-visible` hides the panel when you scroll the trigger away (stick to values all three engines agree on: `always`/`anchors-visible`/`no-overflow` — `anchors-valid` got renamed mid-flight in Safari 27) · `anchor()` isn't transitionable in Firefox · real ARIA menus (arrow-key navigation, `role="menu"`) still need JS — popover gives the panel, not the menu semantics.
4. **Entry/exit pairing:** `@starting-style` + `transition-behavior: allow-discrete` (Baseline 2024, ~91%) for dialog/popover in/out — but `overlay` (keeps top-layer element alive through its exit fade) is **Chromium-only**; elsewhere exits cut short and `@supports` can't detect it — plan an `Element.animate()`-then-close fallback if the fade-out matters.

### Web components for cross-framework design systems

Custom elements + Shadow DOM + `<template>/<slot>` = platform primitives for reusable, framework-agnostic components. **Use when the thing must escape or outlive the framework**: a design-system primitive shared across React/Angular/plain-HTML teams (Spectrum, Carbon, Fluent, Lion, Photoshop-web all ship this way), an embeddable widget dropped into markup you don't control, output that must work as plain HTML. **Don't** stand up a parallel component system for ordinary in-app views — if the codebase has a component model, default to it; if you just need markup, a server include/`<template>` ships zero JS; taking a native element further beats a custom element (free a11y + behavior).

1. **Interop baseline:** **React 19** (Dec 2024) passes the Custom Elements Everywhere suite — property exists → set as property, else attribute; `on*` → event listener (pre-19 needed ref+addEventListener for everything). **Declarative Shadow DOM** (`<template shadowrootmode="open">` — parser-only, not innerHTML; Baseline Feb 2024, ~93%, Widely ~Aug 2026) = server-rendered shadow DOM with **no hydration flicker and it's in the HTML response** — critical because an Apr–May 2026 audit of 240 enterprise sites found **47% of primary content inside shadow roots, 89% of it invisible to AI crawlers** when rendered client-side. React can't hydrate DSD (closed as not-planned) — emit it from Astro/Lit SSR, not React. **ElementInternals** = form participation (all majors; Firefox skips part of the ARIA surface — test there). **Scoped registries** = two versions of one tag (all engines since FF159, Oct 2026). Customized built-ins (`is=`) = **Safari will never ship** — avoid.
2. **Styling across the boundary:** global CSS/Tailwind **don't cross** (the point, and the shock) → theming via **CSS custom properties** (they pierce) + `::part()` for exposed internals. **Accessibility mandatories:** semantic elements inside shadow templates (slots don't change roles) · **ARID id references (`aria-labelledby`, `<label for>`) cannot cross the shadow boundary** — Reference Target is Chromium-only for now, so keep referencing element and target in the same tree or restructure · `attachShadow({mode:'open'})` (closed hides the root from test harnesses and a11y checkers).
3. **Content-bearing vs utility split (the AEO rule):** article bodies, pricing tables, feature lists → **Light DOM** (or slot your content into light DOM — it's in the HTML response) · modals, dropdowns, date pickers, charts → Shadow DOM where encapsulation matters (their contents aren't citation-relevant anyway). Shoelace ships exactly this split.
4. **Authoring stack:** **Lit** (~5 KB, OpenJS Foundation Oct 2025, 10k+ elements inside Google, DSD via `@lit-labs/ssr`) · Stencil (typed + framework wrappers) · FAST (under Fluent). Adoption context: custom elements on 7.8% of desktop pages (2024 Almanac, up from 2%).

### View Transitions in production (2026 state)

Two different features: **same-document** (`document.startViewTransition()`) = **Baseline since 14 Oct 2025** (Chrome 111+, Safari 18, Firefox 144) — ship today · **cross-document** (`@view-transition { navigation: auto }`) = Chrome 126+/Safari 18.2, **Firefox hasn't shipped it — MDN: Limited availability, explicitly not Baseline** — build as enhancement (~⅓ of audience may not see it) or fake navigation client-side for Level-1 semantics everywhere. `:active-view-transition` (root-only "transition in progress" flag) = Baseline 13 Jan 2026.

1. **Same-doc recipe:** wrap the DOM mutation in `startViewTransition(() => updateDOM())` — three promises: `updateCallbackDone` (DOM updated), `ready` (pseudo-tree attached, one frame to animating), `finished` (all done — **run focus management and analytics here, never during**). **`view-transition-name` uniqueness is hard**: two visible elements sharing a name = transition aborts with a console error — on list pages set the name on *only the clicked element* in the click handler *before* calling start (set client-only state in an effect, not server render, or hydration warns). Name the **largest LCP-eligible element** per route + the clicked element; everything else crossfades under the root pair. Keep named elements under ~20/transition; never name inside long lists. `view-transition-class` groups many names for one style block.
2. **Cross-doc rules:** opt-in must be in **both** outgoing and incoming CSS (shared stylesheet = automatic) · only **same-origin, user-initiated** navigations (cross-origin/redirects/form posts skip silently; back/forward *do* fire) · **4-second timeout** — slow TTFB/render-blocking kills it with no warning · images distort by default (independent snapshot sizing — set explicit dimensions) · set types via `pageswap`/`pagereveal` (fire on *every* navigation — check `e.viewTransition` for null) for directional slides with `:active-view-transition-type()`. The `<meta name="view-transition">` tag is deprecated.
3. **Router integrations:** React Router `unstable_viewTransition` on Link/navigate · Vue Router 4.4 `viewTransition: true` · Astro `<ClientRouter/>`. Next.js App Router: wrap `router.push` in startViewTransition + React 19 `startTransition` — but **prefetch aggressively** (default prefetch is viewport-gated; hover-prefetch critical paths) and make `loading.tsx` participate (the skeleton becomes the "after" state — morph stays coherent if it matches the final layout).
4. **Don'ts:** dense data tables (morph reads as a bug — target panels), forms mid-server-action (optimistic update fights the snapshot), modals/drawers (plain CSS transitions are better), animating focus rings (focus lands after `finished`). Reduced motion: `animation: none !important` on `::view-transition-group/old/new(*)` (keeps snapshot mechanism, zeroes motion). Perf: verify the animation runs on the **Compositor track**, not Main; callback >80 ms on a low-end phone = warn; root snapshot = full-page texture (heavy on long pages); scroll timelines pause during transitions.

### Edge SQLite (D1 vs Turso) — read-local, write-primary

Both are single-write-primary SQLite with read replication. **Writes always pay a round trip to the primary** (Tokyo→us-east ≈170–300 ms; same-region <10 ms) — the win is reads.

1. **Models:** **Turso/libSQL** — group: primary region + replicas; SDK routes reads to nearest replica (4–15 ms) · **embedded replicas** sync the full DB file to local disk → reads **0.3–0.8 ms** (no network, no pool, no cold start; needs a persistent filesystem — not Workers; sync-interval staleness 100–350 ms cross-region, `sync()` to force catch-up costs what you'd pay routing to primary; write-once-read-many workloads are the sweet spot) · runtime-agnostic (HTTP/JWT — deploy on Vercel/Fly/VPS unchanged). **Geographic edge replicas are being discontinued for new accounts** (existing paid keep them; new = single-region primary) — verify current offering before architecting around it; "Turso Sync" (explicit push/pull) replaces embedded for filesystem-less runtimes; new Rust engine (ex-Limbo) in beta.
2. **Cloudflare D1** — SQLite inside a Durable Object; replicas across the PoP network, but you must use the **Sessions API** or every query silently goes to the primary: `withSession("first-primary")` for the first query, pass the `x-d1-bookmark` between requests to keep a user's reads ordered after their own writes (30–75 ms replica lag). **Tightly bound to Workers** — no TCP connection string, unusable from Node on Railway/Fly without REST (which adds latency); no interactive transactions (no BEGIN/COMMIT/ROLLBACK); row cap 1 MB, DB 10 GB paid. Zero config, no cold start (<50 ms), replicas free (same rows-read/written rates).
3. **Decision:** Workers-only app → **D1** · need runtime portability or sub-ms local reads with a filesystem → **Turso** · Postgres-shaped needs (joins across big data, multi-region writes, transactions) → Neon/Postgres — Turso writes are 2–3× slower than pooled Postgres wire protocol internationally while reads run 3–6× faster. Measured reality: worst-case Turso read (Sydney P95 39 ms) beats a new TCP connection to domestic Postgres; international *writes* are spinner territory — design for that (optimistic UI, async confirm).
4. **Ops:** watch replica file growth (a 2 GB embedded replica turned 30-s sync into 4–6 s diffs — compaction/partitioning needed) · price both (D1 Free 5M reads/day; Turso Free 500M/mo) · decide consistency per query class: post-write reads → primary/bookmark, dashboards → replica.

### Content Security Policy (strict rollout without breakage)

**Domain allow lists are routinely bypassable** — the strict pattern (OWASP/Google) is nonce- or hash-based `script-src` with `'strict-dynamic'` + `object-src 'none'` + `base-uri 'none'`. Under `'strict-dynamic'`, allowlist sources are *ignored* — trust flows from the nonced/hashed root to everything it loads at runtime (that's the point for tag managers).

1. **Nonce vs hash:** **nonce** = server-rendered per response (fresh cryptographically random ≥128-bit per response — never `Math.random()`, never cached in shared HTML, applied by the *template* not a blanket middleware that would nonce injected scripts too) · **hash** = static/CDN-cached shells (any whitespace change to an inline script changes the hash; needs a build step) · hybrid renderers need both, per route. **Never ship CSP in `<meta>`** — spec drops `report-uri`/`frame-ancestors`/`sandbox` there and Report-Only in meta doesn't exist (a meta policy always enforces).
2. **Rollout ladder:** inventory scripts per page template (payment/login first) → refactor (inline handlers → `addEventListener`, kill `javascript:` URLs and `eval`) → **Report-Only on real traffic ≥2 weeks** alongside the old enforced policy (a report-only CSP blocks nothing — it's a measuring tool) → aggregate reports **by violated directive** (200 reports of one third-party = one source fixes all 200) → validate (CSP Evaluator/Lighthouse + CI test failing on missing header or `'unsafe-inline'` in script-src without nonce/hash) → **enforce in rings** (one low-risk template or % of traffic, watch a week) → rollback = flip the header name back to Report-Only (keep the header in config, not code). Keep reporting directives after enforcement (`disposition: enforce` reports tell you what you missed); send both `report-to` (batched Reporting API, `Reporting-Endpoints` header, HTTPS endpoint mandatory) and `report-uri` during transition; add `'report-sample'` to script-src so reports identify which inline snippet fired.
3. **Coverage discipline:** policy on **every page** — checkout/account/password-reset load different scripts than the landing page · quiet = quiet except extension noise (don't chase it) · keep the current enforced policy while the *next* tightening runs in Report-Only (both headers coexist, enforced applies independently) · `frame-ancestors` only overrides X-Frame-Options when **enforced** (fine — trial in Report-Only with XFO still protecting) · dev needs `'unsafe-eval'` for React stack traces — keep it out of prod policy.
4. **Automation:** CI test asserts header presence + shape; CSP changes reviewed like code; large estates need a central policy service + per-application owner.

### Responsive images (formats, srcset, LCP priority)

Biggest wins per attribute: **right file size** (the 4000px photo shown at 800px is pure waste — resize to max display width before shipping) · **right format** · **right load priority**.

1. **Formats (2026):** **AVIF** ≈50% smaller than JPEG, 20–30% under WebP, >95% support, but *expensive to encode* → default WebP for high-churn uploads, AVIF for high-impact pages · **WebP** 25–35% under JPEG, near-universal, 5–10× faster encode (quality 75–85 ≈ JPEG 85) · photos → AVIF/WebP, transparent graphics → WebP, logos/icons → SVG. `<picture>` order: AVIF source → WebP source → `<img>` JPEG fallback (browser takes first supported; **`fetchpriority` goes on the `<img>`, not `<source>`**). If your CDN negotiates via Accept-header, plain `srcset` suffices.
2. **srcset/sizes mechanics:** `w` descriptors = intrinsic widths (not viewport conditions); `sizes` = your estimate of rendered CSS width per breakpoint (browser multiplies by DPR, picks smallest covering candidate) — **without `sizes` the browser assumes 100vw and over-downloads in narrow columns**; doesn't need pixel-perfect, close is enough · fixed-size (avatars) → `x` descriptors · don't mix `w` and `x` in one srcset · art direction = per-source `media` with its own width/height when aspect ratios differ.
3. **LCP priority (the one-attribute fix):** Google's tests: `fetchpriority="high"` on the LCP image → **2.6 s → 1.9 s LCP** with no format/size change · **never `loading="lazy"` the LCP image** (lazy skips the preload-scanner's first pass — 300 ms–1.5 s delay; the "lazy everything" CMS/plugin habit is a top LCP killer) · `fetchpriority` on **one image per page** (prioritizing everything = prioritizing nothing) · hero as CSS background or script-injected → invisible to discovery: preload it (`<link rel="preload" as="image" imagesrcset/imagesizes fetchpriority="high">`) or — better — render it as `<img>` · below-fold: `loading="lazy"` + `decoding="async"` (modest, minor optimization) · **`width`/`height` attributes always** (intrinsic dims → aspect-ratio reservation → no CLS; pair with `height: auto` in CSS or it distorts).
4. **Pipeline:** build-time generation of AVIF/WebP/JPEG at 3–4 widths wired into templates (Vite/framework image component/image CDN) — then verify per template: identify LCP (Lighthouse/DevTools), wire `<picture>`+srcset, fix priority attributes, re-test *that page*, roll the pattern to the next template.

### Service workers & offline (strategy per resource class)

The fetch handler intercepts every request once controlled — **only `respondWith()` where you have a strategy** (GET only; a rejected respondWith = network error page even though the default would have worked). Strategy is a property of the *resource class*, not taste:

1. **The mapping:** hashed static assets (`app.3f9c.js`, fonts) → **cache-first** (immutable by construction) · HTML/app shell → **network-first with timeout** (Promise.race ~3 s → cache as miss; without a timeout users stare at spinners; **never cache-first `/index.html`** = permanently stale shell) · API reads (lists/dashboards) → **stale-while-revalidate** (`cached || await network` + `event.waitUntil(networkPromise)` so the write survives) · transactions/balances → **network-only** (stale = wrong; queue intents in IndexedDB + Background Sync, keep a manual retry path) · user uploads → cache-first with **TTL + maxEntries** (unbounded growth) · analytics → network-only (caching distorts measurement) · stable-URL-but-changing content (`/css/site.css` unhashed) = the cache-first trap — version the filename or purge.
2. **Lifecycle discipline:** install = precache shell · activate = **delete old caches** (orphaned versions fill quota until the browser evicts *everything*) · the waiting state is the version-skew hazard: `skipWaiting()`+`clients.claim()` = fast iteration but a v2 page served by a v3 worker — safer default = "new version available → reload" toast via `updatefound` · the SW script is byte-compared on navigation (≤24 h) → **serve it `Cache-Control: max-age=0`** and inject a manifest hash so any asset change produces a byte-diff (deploys serving stale bundles are the signature outage — read your generated worker) · scope limited to its directory; no DOM, message-passing only; **persistent state in IndexedDB, never worker globals** (the worker can die between events) · don't cache non-GET; be deliberate with opaque responses (unreadable status → cached errors + padded quota) · `navigator.storage.persist()` is best-effort — never the only copy of user data.
3. **Limits & honesty:** offline replays only what was cached/visited · server work (payments, sign-in) can't finish offline — queue the *intent* · storage is evictable (design for tens of MB, selective caching; Safari tighter than Chrome) · send analytics **from the page** (cached views never reach the server), queue offline events if the numbers matter.
4. **Test:** DevTools → Application → Service Workers → Offline *and* **check Cache Storage contents** (not there = not offline) · **test the update path**: ship change → reload twice → new version took over, old caches gone · real device airplane mode (iOS differs from simulation) · install affordance: stash `beforeinstallprompt`, show after meaningful engagement (never on load); iOS = Share → Add to Home Screen instructions; manifest (icons, standalone, theme-color) + offline worker = install candidate.

### Web authentication (OAuth 2.1 + PKCE, passkeys, token hygiene)

**2026 baseline:** Authorization Code + **PKCE** for everything a person signs in to (SPA, mobile, server-rendered — OAuth 2.1 draft makes PKCE mandatory for *all* clients, S256 only; **implicit flow and ROPC removed**) · client credentials for service-to-service · **passkeys (WebAuthn) for user-facing auth** — phishing-resistant by design, 1B+ activated, supported across Chrome/Safari/Firefox · **use a real IdP** (Auth0/Okta/Keycloak/WorkOS…) — don't build an OAuth server.

1. **Flow selection:** SPA → code+PKCE (can't keep a secret; a stolen code without the verifier is useless) · server-side web → code+PKCE **plus** client secret (PKCE adds a second check, doesn't replace it) · MFA/SSO only works if you *don't* handle the password yourself (why ROPC dies) · **redirect URIs: exact string matching** (RFC 9700 normative — no wildcards/prefix matching) · random `state` generated, stored, verified every transaction (CSRF) · bearer tokens **only in Authorization headers, never query strings** (history/logs/Referer leaks).
2. **Token hygiene:** access tokens 15–60 min · refresh tokens **rotated on every use** (public clients: rotation *or* sender-constraint DPoP/mTLS is MUST) + invalidated on logout · **never localStorage/sessionStorage** (XSS = token theft) → **HttpOnly cookies** or the **BFF pattern** (frontend talks to a proxy that owns tokens entirely — the popular SPA answer) · validate signature/exp/iss/aud on every request · revoke on logout.
3. **Passkey rollout:** register **after first password login** (upgrade prompt at next sign-in; support both during transition) · **multiple passkeys per user** (laptop/phone/hardware key) · **recovery method is mandatory** (lost-device = #1 support ticket) · `userVerification: 'required'` for biometric/PIN · store credential ID + public key only (no secret) · `attestation: 'none'` for most apps · passkeys kill *credential* phishing, not session hijacking — pair with short session TTLs · B2B API clients = client credentials/mTLS, **not** passkeys · FIDO: phishing-resistance comes from origin-bound keys — test the full RP ID configuration.
4. **MFA ladder:** TOTP everywhere as the minimum (recovery codes + trusted devices) · hardware keys for high-value accounts · **SMS = last resort** (SIM-swap) · migration path for password bases: TOTP adoption first, then gradual passkey rollout · auth is ongoing practice — review against the threat landscape, not a one-time implementation.

### Modern CSS cascade (layers, scope, nesting — kill !important)

The cascade order (Cascade 6): **origin/importance → @layer order → specificity → scoping proximity → source order**. Layers let you win *without* specificity — the standard replacement for `!important` wars.

1. **Cascade layers:** declare `@layer base, components, utilities;` up front (order = priority; later normal rules win, earlier wins among `!important` — inverted on purpose) · **unlayered normal styles beat all layered styles** (keep your escape hatch unlayered, or your reset in `base`) · **import third-party CSS into a layer you control** (`@import 'bootstrap' layer(vendor);`) — vendor styles stop needing `!important` to override · framework/plugin authors: never ship `!important`; consumers can't win without it · if you do use `!important`, comment *why*.
2. **Specificity hygiene (the rules people miss):** specificity only compares declarations of the **same origin + importance + layer** (inline style = 1-0-0-0, only beatable by `!important`) · `:is()/:has()/:not()` and **nesting itself add zero weight** — weight comes from their *parameters* (highest in the list; nested rules do add their own specificity like `:is()`) · `&` nesting combinator adds no weight · `:scope` = 0-1-0 like any pseudo-class · prefer lowering the competing selector or raising yours deliberately over reaching for `!important`.
3. **@scope (style scoping, not encapsulation):** `@scope (.card) to (.embedded-card) { … }` — root = upper bound, `to` = lower bound (stops nested components from inheriting) · **scope root contributes nothing to specificity** (bare `h2` inside = (0,0,1), same as outside — Cascade 6 treats it as `:where(:scope)` prepended) · conflicts between scopes resolve by **scoping proximity** (fewest DOM hops wins; unscoped = infinite) — proximity only *breaks ties*; layer order still outranks it (`@layer` + `@scope` stack: scoped component styles in `components`, resets in `base`) · **scoping is one-way**: styles don't leak out, but global cascade leaks *in* (tokens/user stylesheets/a11y overrides keep working — that's the feature; true two-way isolation = Shadow DOM) · gotchas: `.title` inside matches *anywhere* under root (use `:scope > .title` for children); inheritance still crosses the lower boundary; pseudo-elements can't be roots/limits; selectors can't escape the subtree (sibling refs = invalid).
4. **Adoption:** new components get `@scope` + short class names + no prefixes; migrate BEM/CSS Modules incrementally when touched (scoped styles = the styled-components/Vue-scopedCSS model at 0 KB) · keep fallback unscoped rules for older browsers · Shadow DOM stays for third-party widgets/extension UI that must survive hostile host pages · pair with container queries for the size half of a fully-native component model.

### End-to-end testing (Playwright: auto-wait, isolation, flake budget)

E2E proves the user's path through *your* front and back end — not third parties, and not with sleeps.

1. **Locators & assertions:** priority order — `data-test` attrs → ARIA roles/names (`getByRole('button', {name})`) → `getByLabel` → stable CSS → XPath last · **web-first assertions** (`toBeVisible/toHaveText/toHaveURL/toHaveCount`, default 5 s) retry until true; `expect(await l.isVisible())` checks *once* (flaky by construction) · `locator.isVisible()` in `if` = not an assertion; missing `await` = test lies (lint `no-floating-promises`) · auto-waiting checks visible+stable(2 frames)+enabled+receives-events before acting (timeout names the reason: "overlay intercepts pointer events") · **never `waitForTimeout`** (too long on fast days, too short on slow CI) or `networkidle` (modern apps poll/stream forever) — wait for *the signal*: toast, row, URL; for a specific request **start listening before triggering** · `expect(...).toPass()` wraps retried interactions (set an explicit timeout — default 0) · `expect.soft` to collect all failures.
2. **Isolation (prove it, don't assume it):** fresh browser context + own data per test; `fullyParallel` + `--shuffle` (replay with seed) · seed data through your **API** (request fixture), not setup UI clicks · **stub what you don't own** (payments/tiles/random-user APIs) with `page.route`/`route.fulfill` — prove real integrations in a separate small set against provider sandboxes · login once → saved `storageState` (gitignored — cookies!) ; server-side state per parallel worker (`parallelIndex`-keyed accounts) · control time (`page.clock.setFixedTime`, config TZ) for date-dependent text.
3. **Structure:** page objects hold locators/actions, **never assertions** (test says *what*, page says *how*); thin objects, composed components (TableComponent/Modal), page instance via constructor, one selector definition · fixtures via `test.extend` (setup/teardown, only what's asked) · timeouts: test 30 s / assertion 5 s — raise only where slowness is real.
4. **Flake policy:** **0 retries locally** (see flake while writing it) · **≤2 in CI** + `trace: 'on-first-retry'` (every flake leaves evidence; `npx playwright show-trace`) · `failOnFlakyTests` = a pass-on-retry is a **failed test wearing a disguise** · thresholds: <1% over 7 days monitor · 1–5% RCA · >5% block release · causes → fixes: fixed sleeps → web-first assertions · fragile selectors → data-test/ARIA · shared state → isolation · races → `Promise.all([click, waitForResponse])` · dynamic content → timeout'd assertion · workers: 2 in CI rising as flake <1%; shard across runners; tag `@slow` separately · never "fix" with retries=5 or longer sleeps.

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

## Resources

- Core Web Vitals (field vs lab, p75): https://web.dev/articles/vitals · CrUX: https://developer.chrome.com/docs/crux
- Baseline feature status: https://web.dev/baseline · caniuse: https://caniuse.com
- CSS specs: container queries · `@scope` · anchor positioning — MDN Web Docs: https://developer.mozilla.org/en-US/docs/Web/CSS
- Testing: Testing Library principles https://testing-library.com/docs/guiding-principles · Playwright https://playwright.dev · Vitest browser mode https://vitest.dev/guide/browser · MSW https://mswjs.io
- Security: OWASP Top 10:2025 https://top10.owasp.org/2025/ · Trusted Types https://developer.mozilla.org/en-US/docs/Web/Security/Trusted_Types · CSP https://developer.mozilla.org/en-US/docs/Web/HTTP/CSP
- A11y: WCAG 2.2 https://www.w3.org/TR/WCAG22/ · axe-core https://github.com/dequelabs/axe-core
- React 19: https://react.dev/blog/2024/12/05/react-19 · Next.js App Router caching: https://nextjs.org/docs/app/getting-started/caching · RSC: https://react.dev/reference/rsc/server-components
- TanStack Query docs: https://tanstack.com/query/latest · Query key guidance: https://tanstack.com/query/latest/docs/framework/react/guides/query-keys
- next-intl: https://next-intl.dev · react-i18next: https://react.i18next.com · ICU message format: https://unicode-org.github.io/icu/userguide/format_parse/messages/
- WCAG 3.1.1/3.1.2 (language of page/parts): https://www.w3.org/WAI/WCAG22/Understanding/language-of-page
- patterns.dev SSR: https://www.patterns.dev/react/server-side-rendering · React Server Components: https://react.dev/reference/rsc/server-components · Astro islands: https://docs.astro.build/en/concepts/islands/
- web.dev INP: https://web.dev/articles/inp · LoAF: https://developer.chrome.com/docs/web-platform/long-animation-frames · Third Party Web: https://www.thirdpartyweb.today
- CSS anchor positioning: https://developer.mozilla.org/en-US/docs/Web/CSS/CSS_anchor_positioning · Popover API: https://developer.mozilla.org/en-US/docs/Web/HTML/Global_attributes/popover · entry/exit animations: https://developer.chrome.com/blog/entry-exit-animations
- Chrome web components orientation: https://developer.chrome.com/docs/modern-web-guidance/guides/html/web-components · Lit: https://lit.dev · Declarative Shadow DOM: https://developer.mozilla.org/en-US/docs/Web/API/Element/attachShadow
- MDN View Transition API: https://developer.mozilla.org/en-US/docs/Web/API/View_Transition_API · web.dev same-doc transitions: https://developer.chrome.com/docs/web-platform/view-transitions
- Cloudflare D1 Sessions API: https://developers.cloudflare.com/d1/ · Turso: https://turso.tech · libSQL client: https://github.com/tursodatabase/libsql-client
- MDN CSP implementation: https://developer.mozilla.org/en-US/docs/Web/Security/Practical_implementation_guides/CSP · OWASP CSP Cheat Sheet: https://cheatsheetseries.owasp.org/cheatsheets/Content_Security_Policy_Cheat_Sheet.html
- MDN responsive images: https://developer.mozilla.org/en-US/docs/Web/HTML/Responsive_images · web.dev priority hints: https://web.dev/articles/priority-hints
- MDN service worker caching: https://developer.mozilla.org/en-US/docs/Web/Progressive_web_apps/Guides/Caching · Workbox strategies: https://developer.chrome.com/docs/workbox/modules/workbox-recipes
- OAuth 2.1 draft: https://datatracker.ietf.org/doc/html/draft-ietf-oauth-v2-1 · WebAuthn: https://www.w3.org/TR/webauthn-2/ · RFC 9700 (OAuth 2.0 Security BCP)
- MDN cascade layers: https://developer.mozilla.org/en-US/docs/Web/CSS/@layer · MDN @scope: https://developer.mozilla.org/en-US/docs/Web/CSS/@scope
- Playwright best practices: https://playwright.dev/docs/best-practices · Web-first assertions: https://playwright.dev/docs/test-assertions

## Deep reference (`docs/liquid-glass-design-guide.md`)

Search: `frame budget`, `CLS`, `INP`, `service worker`, `progressive enhancement`, `idempotency`, `webhook`, `APCA`, `container quer`, `forms`, `404`, `measure`.
Blocks: Parts 1–140 (fundamentals), 372–431 (components/perf), 432–487 (engineering), 466–475 (API patterns).
