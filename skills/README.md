# Skills Library

Structured skills distilled from the research corpus (`docs/`) and deepened with dedicated 2026 gap-fill research (16 searches: Core Web Vitals, CSS Baseline, iOS/Android platform rules, offline-first sync, design-system governance, DTCG tokens, AE graph-editor craft, research ops/AI, Agent Skills spec, SDD tooling, Storybook/Chromatic gates, web-animation runtimes).

Each directory holds one `SKILL.md` designed to be loaded directly by an AI agent (YAML frontmatter: `name`, `description`, `license`, `metadata`) or used as a human playbook. All seven follow the **Agent Skills open standard** (agentskills.io): folder-matched name, trigger-rich description, <500-line body, numbered steps, Gotchas, validation loop, a **Resources** section of canonical external links, and a deep-reference map back into `docs/`.

**v2.1 deepening (round 2):** frontend testing layers + OWASP 2025 security pass · Flutter vs React Native stack decision · UX-writing/microcopy pass · Lottie-vs-Rive-vs-code delivery formats · product-analytics instrumentation review · Figma Make/MCP AI workflow · context engineering + MCP production playbook.

**v2.2 deepening (round 3):** React 19/App Router production patterns · VoiceOver/TalkBack screen-reader pass (WebAIM #11) · focus-management + live-region rules · View Transitions 2026 implementation status · CSAT/NPS/CES survey design · component API design (compound/polymorphic/7-prop rule) · agent evals harness (capability vs regression, judge calibration).

**v2.3 deepening (round 4):** TanStack Query server-state patterns · Maestro/Detox E2E strategy · dark-theme palette build (halation, elevation ramp) · spring-physics motion vocabulary · A/B statistics rigor (peeking, O'Brien-Fleming, CUPED) · design-system documentation that ships · OWASP LLM Top 10:2026 agent security.

**v2.4 deepening (round 5):** i18n pass (locale routing, plurals, RTL logical properties) · paywall & subscription engineering · navigation/IA pass (5–7 items, mega menus, scent) · 12 animation principles mapped to UI · card sort → tree test loop · Turborepo+Changesets releases · reviewing agent-authored PRs.

**v2.5 deepening (round 6):** per-region rendering strategy (streaming SSR/islands/RSC) · App Intents & system surfaces (iOS 26) · design tokens Figma→code sync (DTCG) · scroll-driven animations (Baseline Oct 2026) · diary studies (longitudinal field capture) · three-layer component test strategy (axe/Chromatic) · context engineering for always-on instruction files.

**v2.6 deepening (round 7):** INP & performance budgets (scheduler.yield, third-party facades, CI gates) · Flutter performance pass (Impeller era, isolates, image decode-at-size) · design-system governance (hybrid model, contribution lanes with SLAs) · form design & validation timing · loading states: skeleton vs spinner evidence · AI-moderated testing trust boundaries · multi-agent orchestration decision rules.

**v2.7 deepening (round 8):** CSS anchor positioning + Popover API (Baseline 2026, library-replacement rules) · RN New Architecture migration (mandatory since 0.82, bridge gone at 0.85) · HIG 2026 Liquid Glass practice (worst-background contrast matrix, user controls as overrides) · entry/exit animations from display:none · research repositories (9% mature — owner, tags, one-click evidence) · dark-pattern compliance review gate (void consent, DSA/FTC/ACCC map) · LLM cost optimization (routing, caching ratios, distillation with evals).

**v2.8 deepening (round 9):** web components for cross-framework design systems (React 19 interop, DSD + crawler visibility, shadow a11y mandatories) · Material 3 Expressive adoption (spring token families, emphasis rules, reduce-motion) · container queries (media=environment, container=component, tight scoping) · haptics as feedback channel (platform contracts, intensity matching) · design critique rituals (formats, blind async, 48-h decision owner) · SUS/UMUX-Lite benchmarks (retired regression, severity pairing) · production RAG (hybrid+RRF k=60, rerank-wide-truncate-shallow, when not to RAG).

**v2.9 deepening (round 10):** View Transitions in production (same-doc Baseline, cross-doc Firefox gap, name uniqueness, router wiring) · ASO (store field matrix, conversion hierarchy, CPP tests, red flags) · typography system (modular scale, variable fonts, self-host loading) · shared element transitions (sharedElement vs sharedBounds, key contract, iOS FLIP reality) · participant recruitment (screeners, incentive bands, fraud infrastructure) · Figma Dev Mode + Code Connect handoff · structured outputs & tool calling (constrained decoding limits, refusal trap, idempotency).

**v3.0 deepening (round 11):** edge SQLite (D1 Sessions API vs Turso embedded replicas, write-primary latency reality) · push permission strategy (one-shot prompt, soft-ask sequencing, rich/notification governance) · empty states (four kinds, ghost rows, loaded-empty rule) · data-viz motion (object constancy, staging beats, honest axes) · onboarding activation (one value event, TTV tiers, step drop-off) · a11y shift-left (axe tag union gotcha, PR gates, manual protocol) · LLM observability (OTel GenAI Development status, content tiers, spend-rate alerts).

**v3.1 deepening (round 12):** strict CSP rollout (nonce vs hash, report-only ladder, reporting endpoints) · mobile CI/CD (caching levers, signing transients, Xcode pinning) · Gestalt grouping (proximity ratios, common region, audit failures) · predictive back (callback contract, progress-driven motion, observer priority) · affinity mapping vs thematic analysis (session protocol, theme claims, AI-draft caution) · component API versioning (consumer-side breaking test, deprecation ladder, Changesets) · prompting for reasoning models (remove hand-holding, effort as the lever, when to stay chat-model).

**v3.2 deepening (round 13):** responsive images (AVIF/WebP economics, srcset sizes math, LCP fetchpriority) · deep links (verified association files, redirect/fingerprint traps, real-tap testing) · adaptive layout (window size classes, pane scaffolds, hinge keep-out) · drag/fling physics (platform decay curves, velocity tracking, edge effects) · survey design (wording bias rewrites, scale balance, order effects, cognitive pilots) · design system ROI (adoption index, fidelity×adoption, honest cost model) · TDD with AI agents (phase prompt contracts, failure catalog, vertical slicing).

**v3.3 deepening (round 14):** service worker strategies (per-resource-class matrix, update path, honest offline limits) · background work (WorkManager quotas, expedited policy, FGS 6-hour rules) · data tables (scale ladder, server-sort trap, semantic markup) · Rive vs Lottie (state machines, runtime/file weight, reduced-motion wrapping) · research ethics & consent (granular GDPR consent, erasure maps, re-identification traps) · visual regression (containerized baselines, changed-vs-all updates, two-tier approval) · multimodal vision (detail-mode cost, failure catalog, two-pass extraction).

**v3.4 deepening (round 15):** web auth (OAuth 2.1 PKCE, passkey rollout, BFF token hygiene) · crash monitoring (release health, Vitals thresholds, symbolication pipeline) · platform navigation (tab/rail/drawer matrix, separate component sets, back-gesture contract) · reduced motion (essentiality test, motion-safe-by-default, WCAG 2.2.2/2.3.3) · usability benchmarking (SEQ bands, completion CIs, time-on-task hygiene) · VPAT/ACR (editions, four conformance terms, refresh lifecycle) · LLM feature UX (TTFT budgets, abort propagation, stream error events, agent-phase states).

**v3.5 deepening (round 16):** modern CSS cascade (layers kill !important, @scope proximity rules, nesting specificity) · mobile security hardening (SPKI pinning with rotation, Play Integrity server-side, MASVS) · iconography (24-grid size scale, aria naming contract, target-size spacing exception) · animation performance (property cost table, will-change discipline, debug protocol) · eye tracking (metrics vocabulary, F/layer-cake/I patterns, why-never-measured) · component library packaging (per-module output, PURE annotations, CI size ratchet) · model upgrade discipline (snapshot pinning, shadow/canary ladder, deprecation calendars).

**v3.6 deepening (round 17):** Playwright e2E (auto-wait vs sleeps, isolation proof, flake thresholds) · app architecture (MVVM single-uiState, MVI reducer determinism, repository vs use-case) · data viz (Cleveland–McGill ranking, palette semantics, zero-baseline honesty) · kinetic typography (stagger/word budgets, technique fit, 2.3.1 flashes) · behavioral analytics (funnel denominators, cohort maturity, censoring traps) · multi-brand theming (contract tokens, @layer brand precedence, per-brand contrast gates) · fine-tune vs RAG (knowledge-vs-behavior split, ladder gates, what each loses).

**v3.7 deepening (round 18):** real-time transport (SSE default with replay/backpressure, WebSocket only when bidirectional, proxy-buffer traps) · offline-first sync (atomic outbox+idempotency, tombstones/cursors, per-entity conflict policy) · search interfaces (facet counts and chips, zero-results recovery, search metrics) · list/FLIP animation (invert-play recipe, stagger caps, when to snap) · heuristic evaluation (3–5 independent evaluators, severity 0–4 after sessions) · headless components (Radix/Base UI/React Aria trade-offs, portal/z-index failures, CI a11y gates) · voice AI (p95 latency budgets, semantic turn detection, barge-in flush <60 ms).

**v3.8 deepening (round 19):** web components (DSD SSR, React 19 interop, shadow/light hybrid) · home-screen widgets (Glance snapshot model, three update triggers, sizing math) · responsive layout (content-first breakpoints, container queries, sidebar ladder) · A/B testing (causal claims only, SRM/CUPED, when not to test) · SVG path animation (draw dash trick, offset-path rotation, morph command-matching) · adoption telemetry (token usage rate in CI, detachment diagnosis, deprecation thresholds) · sampling determinism (temp/top-p/seed honesty, batch-invariant inference).

**v3.9 deepening (round 20):** GraphQL vs REST (N+1/DataLoader, persisted queries, cost budgets) · app startup (Baseline+Startup Profiles, TTID/TTFD, 20 ms trace rule) · settings screens (grouping rules, save semantics, defaults, danger zone) · animation QA (review card, interruption scripts, defect taxonomy) · HEART+GSM (2–3 categories, signal quality, baseline-before-change) · styling architecture (zero-runtime lanes, Tailwind v4 @theme, token guardrails) · text-to-SQL (pipeline stages, deterministic guards, semantic layer over raw SQL).

**v3.10 deepening (round 21):** XSS defense (encode-by-sink, DOMPurify rules, Trusted Types Baseline 2026, strict CSP) · native accessibility (TalkBack/VoiceOver semantics, label-in-name, the audit script) · bulk actions (select/see/confirm/run/recover, scope-named confirms) · parallax (0.2–0.5 speed deltas, ≤3 layers, scroll-driven first) · unmoderated testing (scenario tasks, think-aloud costs, sample bands) · system migration (strangler-fig slices, shadow traffic, decommission discipline) · bias evaluation (fairness definition first, benchmark limits, counterfactual gates).

**v3.11 deepening (round 22):** schema migrations (expand–contract six steps, keyset backfill, lock timeouts) · Compose performance (skippability reports, keys/contentType, derived state, backwards writes) · web fonts (byte budgets, font-display swap/optional, metric-matched fallbacks, CLS <0.05) · animated numbers (digit-wheel model, tabular-nums, single aria announcement) · generative vs evaluative (decision-first choice, sample shapes, synthesis bottleneck) · deprecation lifecycle (stage signals, codemod-with-deprecation, lag measurement) · agent memory (three tiers, hybrid retrieval, summarization drift, namespaces).

**v3.12 deepening (round 23):** adaptive streaming (HLS/DASH device matrix, ABR ladder spacing, LL-HLS part economics) · SwiftUI navigation (typed route enums, path-bound stack traps, deep links as path-building) · multi-step wizards (indicator choice, never-wipe rules, resume, per-step instrumentation) · motion tokens (primitive/semantic/component tiers, close-faster-than-open, gentle reduced-motion) · case studies (six-beat structure, trade-off evidence, proxy metrics) · token pipeline (DTCG exchange, Figma routes, normalize→PR→publish-together) · structured extraction (four layers, strict-mode traps, retry hints, typed failures).

**v3.13 deepening (round 24):** embeddable widgets (iframe vs Web Components matrix, postMessage origin hardening, sandbox tokens) · background work (WorkManager API matrix, expedited quota/Android 16 demotion, backoff) · dark mode (halation canvas, elevation flip, asymmetric contrast CI) · gesture dismissal (1:1 tracking, rubber bands, distance-or-velocity, grab-surface rules) · service blueprints (5×3 structure, line-of-visibility analysis, gap table) · documentation structure (generated vs authored split, page anatomy, AI-readable rules) · hallucination grounding (citation ladder, faithfulness vs correctness, deceptive grounding).

**v3.14 deepening (round 25):** RSC caching (four-layer mental model, server wrapper/client leaf, request memoization limits) · App Review readiness (pre-flight checklist, privacy manifest machinery, rejection response flow) · onboarding & empty states (pattern choice, empty-state anatomy, activation vs retention) · custom cursors (native-first, 32 px rules, gated followers) · interview questions (last-time anchoring, non-leading probes, 80/20 ratio) · adoption playbook (derisk→enable→finish, contribution tiers, rollout phases) · fine-tuning data prep (split-before-clean, dedup ladder, rubric agreement, data cards).

**v3.15 deepening (round 26):** server actions (public-endpoint rule, return-don't-throw, useActionState/useFormStatus, production races) · Android 16 behavior (edge-to-edge enforcement, predictive back migration, staged opt-out) · error messages (recovery taxonomy, next-safe-action copy, state matrix) · micro-interactions (trigger→feedback→loops, timing table, intensity matching) · cognitive walkthrough (four questions, believable-yes discipline, severity bands) · cross-platform parity (sharing spectrum, convention matrix, parity layer) · model routing (cascade economics, calibrated escalation, fallback chains).

**v3.16 deepening (round 27):** View Transitions (same-doc Baseline vs cross-doc enhancement, name uniqueness, pageswap/pagereveal) · Gradle performance (configuration cache discipline, version catalogs, one-change-at-a-time) · content design (voice/tone axes, tone matrix, glossary governance) · scroll snap (mandatory vs proximity, peek carousels, escape rules) · personas (traceability, merge test, synthetic-persona fallacy) · Figma libraries (mode architecture, branches/versions, silent variable updates) · preference optimization (DPO default, RLHF control surface, RLAIF scale limits).

**v3.17 deepening (round 28):** performance budgets (resource gates first, median-of-N, prove the gate) · Android testing (tool selection matrix, golden stability, coverage as regression alarm) · responsive images (AVIF ladder, srcset arithmetic, hero LCP levers) · video backgrounds (autoplay policy, poster-as-LCP, byte ceilings) · enterprise UX (role matrices, permissions as UX, per-role metrics) · component definition of done (Carbon checklist generalized, evidence-based release gate) · quantization (Q4_K_M ladder, eval-every-artifact, bigger-beats-sharper).

**v3.18 deepening (round 29):** offline detection (onLine lies, Background Sync limits, probe-and-reconcile) · edge-to-edge insets (one owner per layer, contentPadding vs padding, test matrix) · form design (single column, blur validation, autofill contract) · spring physics (damping ratio ζ, presets, cross-framework conversion) · event taxonomy (decisions→metrics→events, object_action, steward governance) · web components distribution (DSD+React 19 enablers, ::part contracts, headless gap) · CoT faithfulness (causality+coverage, judge protocols, hint probes).

**v3.19 deepening (round 30):** cascade layers (order before specificity, vendor layering, unlayered override) · Android vitals (threshold table, ANR anatomy, 28-day shadow, API automation) · carousels (engagement evidence, default-no, ARIA floor) · CSS 3D transforms (perspective/preserve-3d, the flattening hunt, vestibular guards) · design critique (brief-first, silent review, levels, severity×confidence) · handoff accuracy (Code Connect mapping, MCP study numbers, drift metrics) · prompt injection (threat map, nonce channels, least-privilege tools, judge hygiene).

**v3.20 deepening (round 31):** streaming & Suspense (independent boundaries, static shell, skeleton CLS contract) · Compose state & UDF (hoist rules, ViewModel pipeline, side-effect menu) · grid vs Flex (one-axis test, named areas, subgrid decks) · hover on touch (media-query gating, 1.4.13, tap-bound reveals) · research repository (four record types, atomic insights, tag governance) · multi-brand theming (semantic-only rule, locked/exposed tokens, brand×mode axes) · tool calling (15–20 cap, 74% argument failures, description quality).

**v3.21 deepening (round 32):** security headers (HSTS staged ramp, CSP report-only promotion, framing posture) · SwiftUI MVVM (@Observable, coordinator cut line, observation traps, TCA/VIPER bounds) · type scale (modular ratios, fluid clamp with rem floors, 14/16 px rules) · scroll-driven recipes (ranges table, shorthand reset, feature-query pattern) · method selection (four questions, interview-survey sequencing, stage×insight matrix) · governance health (baseline anchors, decision velocity, system-shape metrics) · spec-driven development (spec→plan→build→verify loop, status tokens, checkable rules).

**v3.22 deepening (round 33):** WebSocket security (CSWSH, handshake auth, per-connection limits) · Flutter animation (implicit vs explicit, rebuild rules, paint-phase discipline) · mobile navigation (thumb zones, tab-bar semantics, drawer decision) · easing catalog (velocity roles, iOS/Material split, cross-platform default) · remote facilitation (silence calibration, 3-submission gate) · contribution evaluation (five criteria, review SLAs, parallel reviews) · eval harness (golden sets, κ calibration, regression gates).

**v3.23 deepening (round 34):** useEffect races (ignore flag, AbortController, fetch-in-effect waterfalls) · SwiftUI VoiceOver (label/value/hint, combine, doubling bugs) · PWA install (iOS Add-to-Home-Screen reality, per-class cache strategies) · celebration moments (peak-end rule, restraint law, DS primitive spec) · UX maturity (six stages, four factors, anti-ladder) · codemods (producer-ships-migration rule, 80/20 contract) · constraint modes (JSON vs strict vs function calling, valid-but-wrong residual).

**v3.24 deepening (round 35):** CSS :has() (relational pseudo-class, form-validation pattern, nesting rules) · predictive back animations (progress flows, seekable Views recipe, cross-activity) · dashboard design (inverted pyramid, KPI anatomy, data-ink) · loading indicators (decision table, skeleton honesty, 8 s timeout) · workshops (stage scoping, remote discipline, convergence) · Dev Mode workflow (Ready-for-dev loop, annotations, seat math) · memory vs RAG (gut check, start-with rules, PoisonedRAG).

**v3.25 deepening (round 36):** dialog focus (five-rule contract, native showModal, nested edge cases) · scenePhase (three states, per-scene granularity, adaptor gaps) · tooltips (delay/skip-delay, 1.4.13 contract, never essentials) · animation & INP (three-phase pipeline, long-task diet, yield discipline) · usability test report (six sections, three-rater severity, clips over decks) · token naming (decision grammar, tier rules, glossary governance) · GenAI observability (span tree, spec churn, never span streams).

## Index

| Skill | Audience | One-line scope |
|---|---|---|
| [web-development](web-development/SKILL.md) | Frontend & full-stack engineers | Core Web Vitals at p75, CSS Baseline features, APIs, PWAs, a11y floor |
| [app-development](app-development/SKILL.md) | Mobile / native engineers | iOS 26/27 + Android 16 rules, offline-first outbox sync, thumb zones, store ops |
| [ui-design](ui-design/SKILL.md) | Product & visual designers | Components, type/color systems, states, design-system governance & tokens |
| [motion-graphics](motion-graphics/SKILL.md) | Motion & brand designers | Timing/spacing, AE speed-graph craft, CSS vs GSAP decision, reduced-motion |
| [ux-research](ux-research/SKILL.md) | Researchers, PMs, designers | Heuristics, behavioral laws, testing protocols, research ops & honest AI use |
| [design-engineering](design-engineering/SKILL.md) | Design↔code hybrids | DTCG pipeline, Figma sync, Storybook/Chromatic gates, versioning & contribution |
| [ai-workflow](ai-workflow/SKILL.md) | AI-assisted builders | SDD (Spec Kit/Kiro/EARS), Agent Skills standard, hooks, verification loops |

## Conventions

Every skill follows the same shape:

```markdown
---
name: <skill-name>
description: <when an agent should load this skill>
---

# <Skill title>

## Principles      — 5–10 numbered, evidence-backed rules
## Workflows       — ordered steps for the common jobs
## Checklists      — shippable quality gates
## Metrics         — the numbers to hold yourself to
## Anti-patterns   — things the research says fail
## Deep reference  — which docs/ blocks to search for more
```

`## Deep reference` maps each skill back into the 597-part corpus so an agent can escalate from the condensed skill to the full evidence without re-searching the web.
