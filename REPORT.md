# Comprehensive Research Report — Liquid Glass, Dynamic Island & the Digital Design Corpus

**Project:** Deep-research program covering interface design, product UX, engineering patterns, and domain-specific applications
**Compiled:** 2026-12-03 (research rounds 1–10, batches 1–285 + speed-up rounds 10ft–10le)
**Location:** Mangaluru, Karnataka, IN
**Repository:** `design-research-hub`

---

## 1. Executive Summary

This project produced two primary research artifacts and a derived skills library:

| Artifact | Scope | Size | Sources |
|---|---|---|---|
| `docs/liquid-glass-design-guide.md` | 597 parts covering the full digital-product design & engineering surface | ~2.75 MB, 12,511 lines | ~3,899 cited sources |
| `docs/dynamic-island-deep-research.md` | 32 parts on Apple's Dynamic Island interaction paradigm (closed companion report) | ~139 KB, 1,177 lines | 58 searches |
| `skills/` (this repo) | 7 structured, AI-loadable skill files distilled from the corpus | — | derived |

**Scale of research:** ~870 search/retrieval rounds for the Liquid Glass guide (batches 1–285, then 10ft–10le speed-up rounds of 2 fresh topics each) plus 58 Dynamic Island searches — roughly **930 research operations** in total, each round following the cycle: *present previous output → run 2 fresh-topic searches → write content → update source index + footer → present*.

The corpus is deliberately **horizontal** (design/engineering fundamentals, Parts 1–431) and **vertical** (domain applications from hospitality to healthcare to heavy industry, Parts 432–597), so any practitioner can enter from either direction.

---

## 2. Methodology

### 2.1 Research cycle (speed-up rounds)
Every round executed exactly this loop:

1. **Present** the previous round's file state to the user.
2. **Two fresh-topic web searches** — topics chosen to avoid overlap with all prior rounds (a running topic ledger prevented duplicates).
3. **Content edit** — one `edit_file` inserting two new numbered parts before the Source Index anchor, written in the project's compressed house style (`**bold**` claim markers, `·` separators, verbatim-derived stats).
4. **Sources + footer edit** — append round's source list, bump the part count and ~source count in the footer.
5. **Present** the file again.

### 2.2 Quality controls established during the run
- **Untrusted sources banned:** `webcraftingcode.com` identified as AI-fabricated API documentation — never cited.
- **Single-source claims flagged:** andrew.oo iOS 27 accessibility claims marked UNVERIFIED, not stated as fact.
- **Contradiction-aware:** Xcode 26 beta icon back-deployment docs contradicted observed behavior — recorded as "verify per beta."
- **Dead ends recorded:** CSS-only true refraction impossible (Paint Worklet cannot read backdrop pixels; backdrop-filter SVG displacement is Chromium-only, WebKit bug 245510); liquid-dom/WebGPU needs Chrome flags (not shippable).
- **Duplicate/gap audits:** batches 111/130/134 duplicates noted and repaired in Parts 131/150; user-stopped batch 137 left no partial write (Part 157 written fresh).

### 2.3 Style contract
Each part is a compressed, quotable brief: headline claim → supporting mechanics → numbers → a closing "law" (`**the X-law: …**`) that summarizes the rule in one sentence. This makes every part skimmable in 30 seconds or extractable verbatim into a spec.

---

## 3. Corpus Coverage Map

### 3.1 Liquid Glass guide — major blocks

| Parts | Domain | Signature findings (examples) |
|---|---|---|
| 1–140 | Fundamentals | Wallet glass-sampling, Figma 46p/1520c, 16.6/8.3 ms frame budgets, visible-twin law; forms, dashboards, pricing, dark patterns, skeletons, nav, status, View-Transitions, 3D, claymorphism, A/B, dark mode, adaptive logos, slides, seniors, offline, foldables, widgets, uploads, voice, snackbars, CWV, maps, QR, trials, tokens, APCA; TV/wearable/AR/auto/kiosk, critique, shadows, spacing, RTL, DS maturity, wayfinding, reports, color, healthcare, gov, menus, luxury, travel, crisis, music, dating, ticketing, white-label; smart-home, variable fonts, container queries, AI chatbot, push, touch 44–57px; heuristics/Gestalt/laws |
| 141–293 | Behavioral & content | Endowed progress 34/19%, peak-end r=0.581, Von Restorff 15–40%, empty states, settings d=0.68, passkeys, email idempotency 83.6%, filters 28%, microcopy, UTC+IANA, plurals, SR testing GDS 40%, ARIA first-rule, tables, tagged PDF, CSS layers, cancellation 15–30%, loyalty, marketplaces, moderation, 70–80 char, consent, kids, 404/500 <15KB, wizards 5–7, icons 88/60/34%, CLS, changelogs, x-height ≥49–52, OKLCH, :has, chat 280–320px |
| 294–371 | Product verticals I | Video calls ≤8–10, canvas lerp, inbox optimistic, fintech one number, job boards, real estate 65% map, insurance JD Power 871, grocery 4-option, SaaS TTV, autocomplete 80% vs 19%, deflection 40–60%, paywalls, newsletters, referral K>0.2, Duolingo day-7, budgeting, travel offline, AR ±5cm, IoT BLE, e-signature, invoice, expense, time tracking, CRM, status pages, alert fatigue, kanban WIP, audit append-only, webhooks jitter+DLQ, landing heroes 74%/31%, usability 78/68/5.5, HEART, gamification, crypto 43.4%, KYC, CAPTCHA, age assurance, medication caps, sustainable UX 12%, mobile 32.1 WPM, SSO JIT+SCIM, demos 24.35%/3.05%, migration raw export, Load More >90%, breadcrumbs 3–7 |
| 372–431 | Components & patterns | Hamburger NN/g 27/48/50% +106%, mega menu, carousels 40.53%/2.06%, cards 5-layer, tooltips 1.4.13, modals 23-min recovery, badges 99+, progressive disclosure 80%, dropdowns Baymard 82%/31%, toggles default OFF, accordions 5–8, sticky 56–64px, loading 2.29–2.82s, ratings +0.12 −86%, font pairing, measure 45–75, microinteractions 200–500ms, breakpoints 3–5, grid minmax(0,1fr), :where()=0, perf 2.6MB/≤170KB, SW 7-strategy, IO 600px, push 7.9%; GOV.UK autocomplete, PDP video, carts Save-for-Later ~70%, recovery push ladder, express +12%/+7.4%, UGC 5 reviews +270%, live chat <60s P90, welcome 83.63%, win-back ×2.5, deliverability ≥5k <0.3%, widgets 3–5×, pricing $39 +24% decoy, freemium 60/5%, CRO 15–30 |
| 432–487 | Platform & engineering | Tab bars 3–5, app icons 60-real-px, keyboards inputmode/enterkeyhint, gestures 30–50%→80–90%, fonts WCAG four SCs 200%/320px, dark #121212, reduced-motion reduce≠none, scroll-animations compositor, AVIF→WebP→JPEG, progressive enhancement 3-layers; semantic HTML + feature detection; dashboard typography 11–24px; viz ≤6 hue OKLCH; chart selection pie 2–3; sparklines; funnels 4–6; cohorts WAIT newest; A/B dot-and-whisker no-peek-48h; metrics governance; embedded analytics; subscriptions; permissions person-first; impersonation 15–60min; sessions This-device; security alerts; recovery NIST 64-bit; API keys copy-once; 429 per-key; sandbox parity; deprecation four phases; playgrounds; webhooks id-dedup+jitter+DLQ; TTFC recipes Stripe 3min; GraphQL three lanes; opaque cursors; REST 70.2% plural; idempotency V4 UUID 24h; OAuth intersection; docs search 200ms/cmd-K; SDK SemVer; CLI group-resource-operation |
| 476–521 | Ops & collaboration | Feature flags kill-switch sticky-hash; tracing tail-sampling; log viewer click-to-trace; incident IC/scribe six-field postmortem 24–48h; on-call p90 first-ack; error fingerprinting; runbooks two-click; DAG grid+graph; query builder dual-mode; lineage left-to-right; catalog NL synonyms facets 500→5; observability five dims; semantic layer mrr_v2-rename-never; reverse ETL sample payloads; notebooks restart-and-run-all; grids roving-tabindex F2 TSV 100k rows; pivots; builders three-step; FinOps showback five-tag; metering four money states; ad campaigns Autopilot-vs-Suggestion; affiliate four money states; inventory picker rule; logistics five-code status; dispatch one-query timeline; scheduling 409-on-race; payroll state-machine hard gate; onboarding invite-first phase-gated; time-off single-writer balance; performance weighted goals; ATS hash-chained audit; org chart first-two-levels; LMS idempotent Mark complete; knowledge base zero-result hunting; inline commenting private-by-default; version history restore-as-new-draft; multiplayer last-write-wins per property; infinite canvas LOD threshold; async video 3-2-1; shared inbox blocked-second-send; redlining three-group batch; templates auto-match; multi-step forms 2–4 fields/step; survey logic DAG forward-only; configurator stable IDs remove-don't-grey; ROI calculator show-number-before-email |
| 522–597 | Vertical expansion | Forums 5–9 categories/10s findability; Discord forum channels; event apps (server-resident room/time); livestream chat native-source layers; fitness between-sets design; meal planning round-after-merge; reading position-anchored highlights; habit derived streaks scheduled-day logic; link-in-bio five-second test; content calendar Thursday rule; crowdfunding linear path; volunteer capped slots; restaurant linear modifiers; delivery nine-state lifecycle; home services unverified-not-in-search; pet adoption inquiry-not-adoption; dealership static-HTML inventory + <300ms calculator; EV charging reconcile-before-retry; hotel two-way PMS sync; airline one-screen booking; storage quiz-to-unit; laundry chain-of-custody; moving estimate inventory-as-scope; junk removal three-photo-to-tier; mortgage upload/e-sign/scorecard; tax dynamic-refund hero; estate needs-quiz; auction anti-snipe; resale photo-evidence; salon stylist-scoped availability; roadside 2–3s WS dispatch; dog walking report-card; parking floor-map; coworking windowed key grants; equipment rental 48h deposit; flower cutoff-as-clock; gifts order-by formula; cake min-lead date guard; POD 300dpi-at-actual-size; tutoring fit-factors; music term-time slots; tattoo three-part form; auto repair good/soon/now; inspection summary-first; pest plan-card; cleaning recurring-sell-section; solar estimate-rides-with-lead; venue same-day-reply; photographer retainer-tiers; DJ set-build; registry 3-minute contributions; RSVP identity-matching; party 24-hour-deposit; escape room room-attached-slots; bowling lane-math; cinema unified checkout; comedy 2-item-minimum; museum slot-capacity; zoo named-cardholders; ski 8am-accept pricing; water park occupancy-windows; theme park auto-reoptimizing itinerary; go-kart height-gate; axe side-by-side-lanes; trampoline waiver-before-purchase; climbing intro-package; dojo trial-booking calendar 20–40%; yoga one-line-class-rows; CrossFit foundations-gate; Pilates spot-map reformers; spin ten-second-bike-flow; PT completion-not-login; chiropractic condition-pages; dental BAA-forms; med spa 2–3× gallery lift; vet emergency-sticky; grooming deposit 25%→4–8% (researched, final round not written into guide) |

### 3.2 Dynamic Island report (closed)
32 parts covering the paradigm: pill/expanded/compact states, live activities, hardware-constrained layout, animation continuity, interruption hierarchy, accessibility, and cross-platform adoption patterns.

---

## 4. Headline Findings (cross-cutting)

1. **Attention economics are quantified throughout:** endowed progress 34% vs 19%, Von Restorff 15–40%, push opt-in 7.9%, Load More >90% vs pagination, ratings +0.12 stars/−86% negative impact, welcome 83.63%, win-back ×2.5.
2. **Trust is a conversion feature:** unverified providers excluded from search (home services), authenticated-status above-fold (resale), completion-only reviews, published fee worked-examples (auctions), guarantee-with-exclusions-visible (tax).
3. **Real-time systems converge on the same architecture:** WebSocket/SSE over polling, optimistic-with-rollback, idempotency keys (V4 UUID, 24h), 409-on-race, jittered backoff + DLQ, stale-state fallbacks ("locating driver" at 15s).
4. **Capacity is the hidden product:** museum slots per interval, party 24-hour deposit holds, parking reserved≠occupied, salon stylist-scoped durations, storage equipment-minus-one — inventory physics beats visual polish.
5. **Honesty outperforms dark patterns:** truthful urgency only, cost-before-checkout everywhere (solar, storage, POD, med spa), approval-is-not-success (campground), "reduce uncertainty, not create it" (mortgage).
6. **Mobile context is decisive:** 70%+ yoga bookings within 2 hours on phone, 60%+ auction bids on phones, 62–75% hotel traffic mobile at 0.5–1.5% conversion vs 2.5–3.5% desktop, sweaty-hands fitness logging.
7. **AI-era engineering practices matured:** spec-driven development (EARS syntax, <2,000-word specs, living-specs updated in same PR), design engineering as a role ($148K avg US base), completion-tracking ≠ login-tracking.

---

## 5. Skills Library (this repo)

Seven AI-loadable skills were distilled from the corpus, each a `SKILL.md` with frontmatter (name, description) plus structured sections: principles, workflows, checklists, metrics, and anti-patterns.

| Skill | For | Core corpus anchor |
|---|---|---|
| `web-development` | Frontend/full-stack engineers | perf budgets, SW strategies, CSS architecture, API design |
| `app-development` | Mobile/native engineers | platform conventions, offline-first, push, gestures |
| `ui-design` | Product/visual designers | components, layout, typography, color, dark mode |
| `motion-graphics` | Motion/brand designers | timing, easing, keyframe workflow, reduced-motion |
| `ux-research` | Researchers & PMs | heuristics, behavioral laws, testing, metrics |
| `design-engineering` | Design↔code hybrids | tokens, prototyping-in-code, systems contribution |
| `ai-workflow` | AI-assisted builders | spec-driven development, review loops, skills authoring |

### How to use
- **As an AI skill:** point your agent at `skills/<name>/SKILL.md` and ask it to operate under that skill for the task.
- **As a human playbook:** each skill is self-contained; the corpus docs in `docs/` are the deep-reference layer behind every claim.

---

## 6. Repository Structure

```
design-research-hub/
├── README.md                 # entry point, quick start
├── REPORT.md                 # this report
├── LICENSE                   # MIT
├── COPYRIGHT                 # copyright notice
├── docs/
│   ├── liquid-glass-design-guide.md    # 597 parts, ~3,899 sources
│   └── dynamic-island-deep-research.md # 32 parts, closed
└── skills/
    ├── README.md             # skills index
    ├── web-development/SKILL.md
    ├── app-development/SKILL.md
    ├── ui-design/SKILL.md
    ├── motion-graphics/SKILL.md
    ├── ux-research/SKILL.md
    ├── design-engineering/SKILL.md
    └── ai-workflow/SKILL.md
```

---

## 7. Known Limitations

- Source counts are approximate (`~`), accumulated per round.
- The final research round (vet clinic UX + pet grooming booking) was executed — search results are in-conversation — but **not yet written into the guide**; the guide stands at Part 597. Two parts (598–599) remain available to append.
- Some cited sources are vendor blogs (clearly labeled); treat pricing and product claims as date-stamped (2024–2026).
- The corpus is a *design & engineering* corpus, not a legal or medical one; healthcare/gov parts cover UX patterns only.

---

*Report compiled 2026-12-03. Underlying research © 2026 — see `COPYRIGHT` and `LICENSE`.*
