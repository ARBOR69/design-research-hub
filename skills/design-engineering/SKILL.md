---
name: design-engineering
description: "Load for design-to-code work — design tokens and DTCG pipelines, Figma↔code sync, component systems and governance, Storybook/Chromatic testing gates, prototyping in code, or operating as a design engineer. Use when the task mentions tokens, design systems, Storybook, handoff, or visual regression."
license: MIT
metadata:
  version: "3.4"
  corpus: "liquid-glass-design-guide Parts 1-140, 372-487"
---

# Design Engineering Skill

Distilled from the Liquid Glass corpus + 2026 design-engineering research (design-system governance, DTCG, Storybook testing). Deep-reference the map at the end.

## Principles

1. **Tokens are the contract.** Three layers — primitive → semantic → component — each referencing only the layer below; components use **semantic only**. One source of truth for color/space/type/motion/radius; raw values in components are debt that a **CI-failing lint** catches (a lint that doesn't fail the build is a Slack reminder). Prefer OKLCH; generate fg/bg as checked contrast pairs.
2. **The standard is W3C DTCG 2025.10** (first stable Oct 28, 2025): `$value`/`$type`/`$description`/`$deprecated`, `{alias}` chains (keep shallow; circular = invalid), composite tokens (typography/shadow — tooling still uneven here). **Style Dictionary v4** = native DTCG (transitive transforms, ESM); **Terrazzo** = DTCG-native with built-in lint/contrast; **Tokens Studio** bridges Figma→DTCG JSON. Gate the token source with a JSON-Schema check (Ajv) *before* the transform runs.
3. **Figma sync pipeline (2026 reality):** Figma Variables now have 6 types (Color/Number/String/Boolean/Timing/Easing) and import/export DTCG JSON natively — but composites still live as Styles, not Variables, and the Variables REST API needs an Enterprise seat. Pragmatic split: **values** originate in Figma (designers tune visually); **names and structure** originate in the repo (renaming breaks code). Loop: export modes as DTCG JSON → normalize (sorted keys, strip tool metadata) → **PR** (designer approves values; engineer approves anything adding/removing/renaming) → token build + render key components in every mode vs last approved screenshots → merge, then publish the Figma library with the PR link. Figma collections: `_Primitives` (hidden, one mode) → `Theme` (Light/Dark) → `Component` (one mode; aliases inherit theme). Slashes = groups = token path = CSS name; set per-variable **code syntax** so Dev Mode emits your exact `--color-text-primary`.
4. **The prototype is the spec.** Interactive code beats static comps for anything with state or motion; Figma stays for exploration and system docs. ~82% of 2026 UI/UX JDs ask for code prototyping; ~78% ask for design systems.
5. **Gates are one pipeline, not four inboxes:** token lint → visual regression → a11y → API contract, all required on the same PR, running identically for human and agent contributions ("everything that can become a check does; human review is kept for what can't"). Named owner per token/component — enforcement without an owner is a rule waiting for someone tired.
6. **Storybook 10 testing stack:** **@storybook/addon-vitest** turns every story into a Vitest test (Vite projects; test-runner is superseded there but still serves Webpack/markup-snapshot/deployed-Storybook jobs). **Interaction tests** = stories with `play()` functions using `userEvent`/`expect`/`fn()` from `@storybook/test` — accessible queries (`getByRole`/`getByLabelText`), `await` every call, `step()` for traces. **a11y** = addon-a11y (axe-core) — catches up to ~57% of WCAG issues automatically; set `a11y: { test: 'error' }` in preview or it silently stays `'todo'` (warns in UI, fails nothing); `tags: ['!a11y']` only for intentional error states. **Visual** = Chromatic: capture → pixel diff vs baseline → human accept/deny on the PR → required check. TurboSnap (`onlyChanged: true`) cuts snapshot cost 60–90% (needs `fetch-depth: 0`, declare externals for global CSS/fonts, `traceChanged: 'expanded'` for transitive deps); `exitZeroOnChanges: true` + `autoAcceptChanges: main`; axe for a11y regression baselines per component.
7. **Contribution model:** designers open PRs against tokens/components with visual-regression evidence; engineers review behavior, a11y, perf. One system, one repo lane — no parallel "design-only" library. IBM Carbon's ladder: Light/Medium/Heavy gated by a steering committee; WCAG AA + docs required before entering the shared library.
8. **Version like software:** independent per-package versions (Changesets) — tokens and components move on different rhythms; consumer-unchanged-render = **major**, additive back-compatible = **minor**, API-untouched fix = **patch**; deprecation announced at decision day, functional-with-warning ≥2 minor releases before removal; changelogs written for designers *and* engineers; teams pin and upgrade on their own schedule.
9. **Motion & a11y in the system:** durations/easings/distance as tokens ("no duration or easing literal anywhere" is a checkable rule object); reduced-motion co-designed; springs tuned once per component class. Bake the *larger* target (44 pt/48 dp) into primitives; 94.8% of home pages have WCAG violations — fix once, inherit everywhere.
10. **AI-assisted loops:** a prompt-to-component pipeline must read token definitions and prop schemas (not a screenshot and a vibe) — that's the whole point of the machine-readable layer. Spec-first, small diffs, gates before merge; the design engineer is the human in the loop for taste *and* correctness. (US avg base ~$148k in 2026; Vercel/Linear-type orgs hire for both halves.)

## Workflows

### Token change
Propose in the system repo with before/after visual diff → APCA matrix on affected semantic pairs → JSON-Schema lint → codemod consumers → semver decision (consumer-visible render change = major) → changelog with screenshots → publish code, then Figma.

### Component PR
Spec (states + behavior) → implement with `play()` tests → a11y gate (`test: 'error'`, keyboard path) → Chromatic diff attached → Storybook docs with real data → design reviews the *running story* in the PR.

### Figma → code
Agree fidelity boundary → export tokens (variables/DTCG), never measure screenshots → build in Storybook with real shapes → design signs off on the diff, not a file.

### AI-assisted design workflow (Figma Make + MCP)

Context: Figma's **State of the Designer 2026** (906 designers) — 72% now use generative AI, 98% increased usage in the past year, 91% say it improves **quality** (not just speed), 89% work faster, and **60% of Figma files created last year were made by non-designers**.

1. **Prompt with system context, not vibes.** A **Make kit** injects your design library's variables, components, and guidelines so output stays on-brand; under-describing ("a dashboard") is the #1 beginner mistake — describe audience, job, and constraints ("support team tracking open tickets, filters by priority, queue view").
2. **Know what each tool is for:** *First Draft* = sections/screens wireframe→hi-fi (Figma's own UI libs, not yours); *Replace content* = realistic copy instead of lorem; *Add interactions* = wire top-level frames automatically; *Make* = full prompt→interactive prototype with real data (Supabase) — but it lives in **its own environment**: outputs are prototypes, **not editable Design layers**, credits burn fast (free 500/mo, Pro 3,000), and brand application sometimes makes designs *worse*.
3. **The handoff spine:** **Dev Mode AI** emits HTML/CSS/Tailwind/SwiftUI/Compose with layout-aware structure → **Code Connect** maps Figma components to code components (CLI supports slots + prop mapping) so AI hitting a component looks up the mapping first → **Figma MCP server** lets Claude Code/Cursor pull layers as code *and* push code back as editable layers ("Code to canvas").
4. **Hard rule:** Make/Sites output is **prototype-grade** — known criticism includes inaccessible generated code. Human review for a11y, semantics, and production readiness before anything ships; the design system + Code Connect + MCP + human-engineered IDE loop is the robust path, not prompt-to-prod.

### Component API design (the 3-year test)

1. **>7–8 props = composition, not configuration.** Boolean variant props fail the day you need a new variant and permit illegal states (`isPrimary && isDanger`) — use TypeScript **union types** for mutually exclusive choices so illegal states are unrepresentable. Simple cases always become complex: configuration for the simple, composition for the complex.
2. **Compound components** for multi-region structures (header/body/footer, Tabs, Accordion): parent owns state via context, children own rendering; namespace exports (`Tabs.List/Trigger/Content`); `useId()` for hydration-safe generated aria IDs; throw a helpful error outside the parent; expose a `useXContext()` hook for advanced consumers; memoize context value (inline objects re-render every subscriber). Don't wrap a plain Button in `<Button.Label>` — leaf/stable use cases stay prop-driven.
3. **Controlled *and* uncontrolled with one mental model:** explicit `value`/`defaultValue`, `open`/`defaultOpen` — never both semantics half-implemented. State reducer (`dispatch` interception) lets consumers override transitions (Downshift/React Query style) without the library anticipating every case.
4. **Polymorphism (`as`) narrow and typed:** `PolymorphicProps<E extends ElementType>` keeps TS inferring `href` for `as="a"` and rejects it on `button`. Use only for **primitives** (Button/Text/Box) where semantics genuinely vary — never DataTable/Modal (a Modal is always a dialog). `as="a"` for real links; breaking semantics = a11y bug.
5. **Escape hatches always:** `className` + `...rest` spread onto the root (data-testid, aria-*, handlers without API churn). One level of slotProps beats leaking internals. Hierarchy 2026: **hooks for logic, composition for UI, render props almost never.**
6. **Docs one-question-per-component:** what it solves, typical usage, a11y requirements, stable vs advanced props. **Test where failure is expensive:** Modal keyboard/focus trap, Form labels/errors/aria, Button disabled+focus — user-level assertions (roles/labels), not DOM structure. **Server-compatible by default:** Text/Box/Card ship zero JS; only interactive leaves (Dropdown/Dialog/Tabs) get `'use client'` — a design system where everything is client-only bloats every route.

### Design-system documentation (docs people actually use)

1. **Organize around decisions, not descriptions:** every component page answers *"should I use it, which variant, what breaks"* **before** anything else — "Use a Dialog for actions that block the page" before explaining what a Dialog is. Name the alternative every time and link it; conditions before instructions ("If the action deletes data, use the destructive variant").
2. **Component page anatomy:** what it is + when to use (and what to use instead) · props table **generated from TypeScript types** · variants and all states · anatomy labels using **code part names** (CardHeader, not "top area") · accessibility notes (keyboard, focus, SR) · do/don't pairs — *same content both ways so the mistake is the only thing that changes* · a **live rendered instance** (screenshots can't show hover/focus/loading/keyboard) · changelog at the bottom.
3. **Sync is the whole game:** docs that drift are *worse than none* (actively misleading). Generate from code (Storybook **Autodocs** — tag `autodocs`, props from TS, stories as examples); "docs updated" is part of the DoD for any API/behavior PR; every page has an **owner + review date**. Story rule: one story per *meaningful state*, not per prop combo (40 permutations = what Controls is for).
4. **Stack:** Storybook = developer-facing source of truth (in-repo, versioned with code) + a designer-facing layer (Zeroheight/Figma) that *embeds* stories rather than copying them — component reference generated from code, everything else links to it. Minimum addons: Controls, Docs, Accessibility (+Viewport, Interactions as needed). **Defer visual regression until 20–30 stable components** — turning Chromatic on while components change weekly trains the team to ignore it (the #1 reason teams abandon it).
5. **Measure the docs:** repeat support questions per component (2 identical in a month = missing answer) · zero-result searches · forks/detaches (a team rebuilding = missing use case) · **time-to-first-correct-use** (new hire builds a form from docs alone; note where they stop) · repeated review comments → new do/don't pair. Fix the most-asked page first.
6. **Bonus — agents read your docs:** a Storybook MCP server gave AI agents **12.8% better component usage, 2.76× faster, 27% fewer tokens** — the same docs that help humans make agents conformant.

### Monorepo release pipeline (Turborepo + Changesets)

1. **Stack:** pnpm workspaces (cleanest 2026 baseline) + **Turborepo** task graph (`tasks` key in 2.x, not `pipeline`; `dependsOn: ["^build"]` = deps build first; declare `outputs: ["dist/**"]` for caching) + **Changesets** for versioning (it writes files — not a build tool or CI system).
2. **The workflow:** change lands → `pnpm changeset` (which packages, patch/minor/major, changelog line) → commit the `.changeset/*.md` **with the PR** so reviewers see release impact → merge → `changesets/action` opens/updates a **"Version Packages" PR** → merge that → action runs `changeset publish` → npm publish + git tags → `git push --follow-tags`.
3. **Config gotchas:** `"access": "public"` (default `restricted` rejects scoped public packages with a confusing 401) · `"linked": [["@myds/*"]]` so a tokens bump auto-bumps dependent ui (else: ui@1.2.0 still declares old tokens@1.0.0) · `fixed` for lockstep groups · `updateInternalDependencies: "patch"` · version PR needs `pnpm install --no-frozen-lockfile` (version just changed package.jsons) · npm **Automation token** as `NPM_TOKEN` + repo Settings → Actions → read-write + "allow Actions to create PRs".
4. **CI efficiency:** `fetch-depth: 0` (Turborepo diffs against origin/main) + `turbo run lint test build --filter="...[origin/main]"` (changed packages *and their dependents*) + remote cache via `TURBO_TOKEN`/`TURBO_TEAM` so untouched packages never rebuild.
5. **Publishable packages:** `tsup` (ESM+CJS + .d.ts) with `"prepublishOnly": "pnpm build"`; dry-run `changeset publish --dry-run` first; private docs/config packages stay unpublished. Changeset bot warns on PRs missing a changeset.

### Component test strategy: three layers + one review gate

Three distinct layers catch different bugs — you need all three:

1. **Component API tests** (Vitest + Testing Library): props → behavior, 60–90 s in parallel — the hard pass/fail gate. Add `jest-axe`/`toHaveNoViolations` renders for cheap a11y regression.
2. **Accessibility tests:** axe-core via Storybook's a11y addon (every story = a test case, zero extra code) — but automated testing catches only **~30–40% of real WCAG violations**; the rest needs humans (keyboard-trap the modal, actually run VoiceOver/NVDA on core interactives). Run axe in CI as a **blocking** check; "Incomplete" findings (contrast over gradients) need human eyes. New-violation-baseline tracking (Chromatic tracks by violation type + DOM node + bounding box) lets you fix incrementally without a wall of red.
3. **Visual regression:** Playwright's `toHaveScreenshot()` (free, same OS/browser/viewport **every** time — macOS vs Ubuntu baselines never match) or **Chromatic** (cloud, side-by-side diffs, designer-friendly approval, branch-aware baselines). Determinism rules: fixed mock data, frozen timers, disabled animations (`.chromatic.delay` for CSS anims), stable A/B variant or excluded pages; per-component diff thresholds (0px plain button, 2–12% for backdrop-filter/glass) beat global tolerance; **TurboSnap/onlyChanged** re-captures only affected stories (fetch-depth: 0 in CI).
4. **Gate discipline:** stories = the coverage universe (every user-facing component × default/hover/disabled/loading/error/empty states) · build Storybook **in CI against the PR branch**, never a dev's local uncommitted baselines · intentional visual change = author accepts baseline + screenshot in PR description (a diff on a PR that "shouldn't" touch visuals = instant flag) · hard gate (tests/a11y fail = no merge) vs soft gate (Chromatic pending until dashboard approval, `exitZeroOnChanges`) · label issues caught "Visual Regression Fixed" to prove system value at renewal.

### Governance & contribution model

Curtis's three archetypes (2015, still the industry's map): **Solitary** (one team for itself) · **Centralized** (dedicated team for everyone — fails when the review queue grows faster than it clears) · **Federated** (product-team reps co-author — fails without governance: "drift wearing a costume"). **Hybrid** is the mature default: core team owns foundations (tokens, primitives, docs standards, the *contribution process*), product teams extend within boundaries. Core team sweet spot: **3–5 people** (design lead, eng lead, docs/tooling owner) — 8-person cores spend more time aligning than building.

1. **Tiered contribution lanes with SLAs** (publish them — silence pushes teams to build their own): *Fix* (missing focus ring → any maintainer, days, patch) · *Extend* (new Button size → 1 designer + 1 eng, 1–2 weeks, minor) · *Propose* (bulk-action pattern → system team + product evidence, decision in 2 weeks, no version yet) · *Add* (build+publish → 1–2 sprints, minor) · *Remove* (retire → system team + affected leads, one deprecation cycle, major). RFC template = problem, proposed API, alternatives, accessibility plan, migration impact; **one page, one reviewer** (five-page templates with triple sign-off = zero contributions).
2. **Decision classes:** core components → central approval (ripples everywhere) · product-specific → team autonomy + light design review · breaking changes → RFC + documented migration window · gates = automated tests + design checklist + a11y audit. Two-stage review: suitability check <24 h ("is this even a system component?") → full technical/design review. Every proposal answered within target **even when the answer is "not yet."**
3. **Rituals:** council of 4–6 (design/eng/DS leads + 2–3 product reps), fixed schedule, ~10 min/proposal (3 context, 5 discussion, 2 decision), pre-reads 48 h ahead or defer · **weekly office hours** (no agenda — repeated questions = documentation gaps) · ADRs one page (Title/Context/Decision/Status/Consequences, Nygard) linked from component pages · release notes framed as value ("date picker that handles time zones" > "Added DatePicker") · contributions in performance reviews / % sprint capacity.
4. **Measure flow, not output:** decision velocity (slow governance breeds workarounds) · contribution lead time per lane · proposal response rate · **adoption at component level**: usage breadth vs **coverage depth** (a team may use your Button everywhere and build everything else custom — 70–80% system coverage per screen is healthy; 20–30% custom is expected) · Figma library analytics (insertions/**detach rate** by team) · quality-compliance % through gates · breaking-change frequency (too many = bad API design; zero = not evolving) · team satisfaction pulse (declines *before* adoption metrics do).

### Dark-pattern compliance as a design review gate

Regulators now read **interface design itself** as the evidence. California's statutory definition is the template in wide use: *"a user interface designed or manipulated with the substantial effect of subverting or impairing user autonomy, decision-making, or choice"* — and **consent obtained through a dark pattern is legally not consent** (void: everything done in reliance on it loses its basis; Delaware/NJ copy this, plus incorporate FTC practice by reference). GDPR enforcement runs through **Art. 5(1)(a) fairness**: pre-ticked boxes, accept buttons dwarfing reject, confirmshaming, multi-click reject flows = dark patterns even when transparently disclosed. Cumulative GDPR fines passed **€7.1 bn** (Jan 2026 survey).

1. **The regulatory map (know which regime bites):** EU — DSA Art. 25 (platform interfaces; Recital 67 examples: re-prompting settled choices, **cancel harder than sign-up**, near-immutable defaults), UCPD (leading choices: brighter/larger "accept"), DMA Art. 5/13, AI Act Art. 5(1) (subliminal/manipulative), CRD Art. 16e (dark patterns in **distance financial contracts from Jun 19, 2026**), pending **Digital Fairness Act** (deceptive + addictive design — check status before relying on it) · US — no federal statute; FTC Act §5 + ROSCA (hard-to-cancel subscriptions keep getting litigated even after the click-to-cancel rule was vacated *procedurally* — 8th Cir. 2025, re-ANPR Mar 2026), state laws (CA/CO/CT definitions), TX v. Hisense (one-click enroll vs multi-step opt-out) · AU — ACCC enforcement priority 2026-27: A$15M Emma Sleep (countdown timers, phantom strikethroughs), A$10M JustAnswer, eHarmony renewal pricing.
2. **The design tests to run in review:** is cancel **materially easier** than sign-up? are accept/reject **symmetrical** (size, color, clicks — one-click accept + five-click reject fails)? any **pre-ticked** boxes or defaults that are "very difficult to change"? confirmshaming ("No, I hate saving money")? fake urgency/scarcity (lawful only when genuinely true — *the interface looks identical either way*)? hidden costs until checkout? repeated re-prompting of a settled choice? — intent is "not determinative but a factor": knowing and not remedying counts; deliberate ignorance counts against you.
3. **Wire it into the pipeline:** add these as checklist items in the contribution/design review gate (they're review criteria, not after-the-fact legal audits) · audit **consent experiences as a regulator would** quarterly (symmetry, granularity, revocability) · for subscription flows keep the paywall-disclosure rules (app-development) *and* this symmetry test — both regimes apply simultaneously · keep evidence: when scarcity is real, document the stock data; the identical UI with no backing is the violation.

### Design critique as a repeatable ritual

A critique is **formative feedback on work in progress — not a vote to approve**. Four phases every time: presenter states goals/constraints → focused discussion → someone captures decisions → next steps with owners. Roles: **presenter** (open, not defensive), **facilitator** (timebox, redirects solutionizing back to stated goals, draws out quiet voices), **recorder** (decisions + open questions written live, separate from chat — nothing survives on memory).

1. **The brief (sent ahead, or the meeting starts cold):** 3-sentence problem summary · stage (exploration / refinement / final) · what feedback IS wanted · **what it is NOT** (locked decisions) · 1–2 specific decision questions · links with clear entry points. "Looks good" replies = the invitation was vague, not the room.
2. **Format selection:** *Open crit* — early exploration, high energy/low structure, 30–45 min · *Structured crit* — refinement; each reviewer ranks feedback against the brief, 45–60 min · *Silent crit* — everyone writes on the canvas first (equitable: juniors and slow-thinkers get heard; kills anchoring), live session only resolves disagreements · *FYI/context-share* — async recorded walkthrough + 48-h comment window, **no live meeting** · *skip entirely* — the work only needs approval, a factual answer, or an implementation review (naming the real meeting prevents disguised sign-off).
3. **Async-first mechanics:** three-part brief (problem / constraints / decisions wanted) → **blind first-pass comments** (hidden until timer — Figma blind feedback) to stop anchoring → 90-second voice-over walkthrough → comments anchored to specific layers with category tags `[Usability] [Consistency] [A11y] [Business]` → **cluster, don't count** (volume ≠ correctness; group by decision/task) → **48-hour shot clock**, one **named decision owner** writes the close: "Going with option B because X; here's what we're not doing and why" → pin the decision **on the canvas next to the artifact**, not in Slack.
4. **Live 60-minute run sheet:** 5 framing → 10 silent canvas review → 25 discussion (each reviewer presents top 2; comments use *I-statement + exact element + why*; tie to the brief or it's taste) → 10 decisions/actions (change now / investigate / keep-as-is + reason / outside scope) → 5 close. **Small room**: presenter + 2–4 design peers + ≤1 cross-functional when needed; informed stakeholders get the recording. 15-min async check-in at 48 h: applied? new issues? ready to ship?
5. **Kill the failure modes:** no follow-up (decisions evaporate in Slack — same-day send-out is non-negotiable) · contradictory comments (surface the differing *assumptions*; let objective/evidence/constraint decide) · feedback too late (smaller window, state what closes when it does) · dominant voices (rounds, written share, or direct invitation — silence ≠ agreement) · scope creep (park it with an owner).

### Design-to-code handoff (Figma Dev Mode + Code Connect + MCP)

Handoff is a **status + read-only view**, not a conversation: designer marks a frame **Ready for dev** → notified devs inspect → edits flip it to **Changed** (nobody sets that by hand) → **Compare changes** diffs against the last version / **Compare with main component** for detaches → the PR's preview is checked against the Ready-for-dev frame (**design QA on the PR**). Seats (Nov 2026): **Dev $12/mo** (inspect, snippets, Code Connect — $4 under Full) · Full $16 (edit + annotate) · Collab $3 (basic inspection) · **no Dev Mode on Starter**.

1. **Prepare the file before kickoff:** bind variables with **code syntax** so devs see token names, not hex · annotate states/breakpoints a static frame can't show · mark Ready for dev **one section at a time** · add dev resources (GitHub/Storybook/VS Code links — propagate to instances) · right people on the right seat *before* the work starts.
2. **Code Connect = the real fix for generic snippets:** maps production components → Figma components so Dev Mode shows *your* Button, not autogenerated CSS. Two routes, combinable: **UI** (in Figma, GitHub-connected or manual paths, one component → many code impls — React/SwiftUI/Compose/Vue — but shows only file/name + AI previews in Inspect) vs **CLI** (`npx @figma/code-connect` → `.figma.tsx` template files next to components → `publish` → **real snippets + property-mapped dynamic examples in Inspect**; CLI-made connections viewable but only CLI-editable; framework parsers deprecated — migrate to templates). Treat `.figma.tsx` as first-class code: commit with the component, review in PRs, update when the API changes. **Caveat:** UI-connected components don't render code snippets in Inspect — CLI required for that.
3. **MCP for agent workflows:** remote endpoint (`mcp.figma.com`) preferred over desktop-local; streams structured design metadata (component names, constraints, tokens, layer tree) instead of screenshots — with Code Connect published the agent reaches for **your** components. Rate limits: ~200 calls/day (Professional/Org Dev/Full; 10–15/min), 600 (Enterprise), **6/month on Starter/Collab**. Bidirectional Claude Code integration (Feb 2026): design→code and code→canvas.
4. **Snippets reality check:** CSS/Swift/Kotlin only — no React/Tailwind without Code Connect/plugins; snippet ≠ agent output (no conversation context). Teams *without* a design system: start with variables + annotations + dev resources, add Code Connect later.

### Accessibility shift-left (CI protocol that catches regressions)

**Automation finds ~⅓–½ of WCAG issues** (roughly 42% of 2.2 AA criteria are un-automatable — focus order, alt-text meaning, reading order). Automate the deterministic half; schedule the judgment half.

1. **PR gate (fast, per-flow):** `@axe-core/playwright` (the official Deque package — **not** the deprecated `axe-playwright`) — one a11y test **per route/flow**, not bolted onto a functional test (a failure must name the page + criterion, not bury in a button-click assert) · **tag gotcha: `runOnly` tags are union, not inheritance** — `wcag22aa` alone only enables 2.2's *new* rules; list `wcag2a, wcag2aa, wcag21a, wcag21aa, wcag22aa` explicitly · fail PR on **critical+serious** impact only (moderate/minor = warnings, burn down in quarterly a11y sprints) · `incomplete` = human-needed (contrast over images, context-dependent ARIA) — never treat as pass · known issues: `.exclude()` a tracked element or `.disableRules()` one rule site-wide, never skip the suite · loop the scan across your CSS breakpoints (375/768/1440 — target-size failures hide at 768) · `eslint-plugin-jsx-a11y` at commit time + `jest-axe` at component level.
2. **Complementary layers:** Lighthouse/CI assertion for trend visibility (subset of axe, no structured per-criterion data — don't gate on score alone) · **Playwright `toMatchAriaSnapshot()`** catches structural regressions (removed roles, broken labels) · nightly full-site scan on staging with baseline updates via explicit commit · production monitoring post-release.
3. **Manual protocol (recurring, keyboard + screen reader):** read the page in reading mode · walk the primary flow with SR on (forms/checkout/search) · verify dynamic content announces (live regions, loading→loaded, error recovery understandable without sighted help) · tab-everything (focus visible per 2.4.11, Enter/Space activate, Esc closes, no keyboard trap) · most-missed automated 2.2 criteria: 2.4.11 Focus Appearance, 2.5.8 Target Size, 3.3.7/3.3.8 Accessible Authentication — plan manual checks for these.
4. **Metrics:** new critical violations per PR target **0** (block) · % critical user flows with a11y tests (target 100%) · **MTTR from issue→PR merge, trend quarterly** · review the a11y log at every sprint planning.

### Component API versioning & deprecation (the trust contract)

A version number must let a consumer gauge risk **without reading the changelog**: patch = safe auto-take · minor = backward-compatible addition · major = expect to change call sites. **Start from the consumer's code:** if their unchanged implementation now renders/behaves differently, that's major — token rename, prop removal, default flip, changed keyboard/a11y behavior — *even when your PR looks trivial*. The public API is more than props: **token names + semantics, generated CSS custom properties, supported theme contexts, a11y behavior, documented DOM/styling hooks** are all contract.

1. **The public API surface** = props + tokens + a11y + documented hooks · DTCG's `$deprecated` metadata lives **in the token file** ("Use button.background instead. Will be removed in 3.0.") so migrations aren't Slack archaeology · deprecations ship in a **minor**, removals only in a **major** (semver requirement) — never surprise-merge a breaking change.
2. **Deprecation ladder (announce the day you decide, not the day you remove):** mark deprecated (Storybook label, TS `@deprecated`, docs) → non-blocking dev runtime warnings for high-impact cases → **preferred replacement with before/after examples** → keep functional **≥2 minor cycles or until the next major** → remove only in a planned major with migration guidance · **codemod for mechanical changes** (jscodeshift; even a 70%-coverage codemod turns a deprecation window into a command) + lint rules flagging deprecated tokens in CI.
3. **Release mechanics:** **Changesets** over hand-rolled versioning — each PR declares intent (patch for tokens, major for button) in one file; tool computes bumps, inter-package deps, changelogs · **independent versioning per package** (tokens change on a different rhythm than components — lockstep means an unrelated token tweak drags a major through every component until majors stop meaning anything) · compatibility policy: current major + one previous during rollout · channels (canary → beta → rc → stable) only if teams will actually test them · Renovate: minors/patches auto-merge, **each major its own PR waiting for a human**; dependency dashboard lists pending DS versions.
4. **Migration success metric:** **how many consuming apps still sit on the previous major at quarter-end** — if it doesn't fall during your window, the window is too short or the codemod doesn't exist; a longer announcement won't fix it · upgrade notes for humans: who's affected, what breaks, what to retest, a11y/layout/theming impact · keep old+new coexisting **intentionally time-bounded**, not open-ended · patch releases stay low-risk (a hidden behavior shift in a patch kills patch-upgrade trust).

### Design system adoption & ROI (baselines before bragging)

Operational vanity (component count, Figma opens, npm downloads) proves the system *exists*, not that it *works*. Two measurement sins: **no pre-rollout baseline** (no credible impact ever) and **counting library size while 60–80% of components sit unused** (thin-and-used beats broad-and-dead).

1. **The baseline audit (weeks 1–4):** inventory every UI component/color/spacing across products → count duplicates ("27 button variants → 6" is your first metric) · measure time-to-implement a common UI feature · UI defect counts by category · handoff questions/design-QA comments per feature · one squad's shipped UI reviewed for repeated patterns — this evidence base funds both the ROI case and the component roadmap (top-20 components first).
2. **Adoption Index (weighted):** C component usage in real code/Figma (40%) + P standardized pattern usage — forms/nav/onboarding/error (30%) + V on latest versions, not legacy forks (20%) + A WCAG compliance (10%) → bands: 60–70% minimum, 80–85% good, 90–95% target. Track **by team/product area in production** (not library opens), trended monthly; zeroheight 2026: adoption & awareness remains the #1 challenge for the fifth year running.
3. **Fidelity × adoption (the Figma guide's two-axis read):** high adoption + low modification = working · high adoption + **high detach/override rate = components too inflexible** (teams fork instead of extend) · also watch token overrides, exception/contribution volume (those requests *are* product reality).
4. **Outcome KPIs (pair every adoption number with an outcome):** time-to-implement trend · **UI defect density per release** (case: −31%) · a11y regressions per release (axe CI) · cycle time design→merged (Sparkbox/Carbon: **4.2 h → 2.0 h median**, −47%) · design-QA comments per feature · task success on flows the system standardizes · docs success (zero-result searches, unanswered Slack questions).
5. **ROI math (honest version):** quarterly value = time saved on repeat UI work + avoided rework + avoided quality risk (blended rate × hours; example: 3 squads × 12 h/sprint × $110 = $3,960/sprint before bug/onboarding gains) − quarterly cost (team time 0.5–1.0 FTE ≈ $75–220k/yr loaded + tooling: Chromatic/registry/CDN $90–250k/yr total for larger orgs) · **model years 2–3 maintenance explicitly or the case collapses at the leadership question** · payback logic: 6-engineer team, 20% time savings ≈ $192k/yr → build pays back in <12 months if under that · adoption targets in OKRs (50% of sprint deliverables at 6 mo, 70% at 12 mo; top-20 screen coverage at 3 mo) · report quarterly: adoption, replaced-bespoke count, time-saved per engineer.

### Visual regression testing (baselines are code)

Capture → diff against committed baseline → review → approve (intentional) or reject (bug). Three comparison layers in 2026: **pixels** (`toHaveScreenshot()`, pixelmatch, YIQ threshold 0.2 default + `maxDiffPixels`/`maxDiffPixelRatio` ~0.01) · **structure** (`toMatchAriaSnapshot()` — a vanished button fails even when pixels look fine) · **semantic** (AI reviewers label each diff bug-vs-intent — enable only after a week of measuring noise; if >50% of failures are rendering noise, fix stabilisation first or the classifier learns to hide nondeterminism).

1. **Determinism rules (flaky visual tests are worse than none — they train the team to ignore failures):** **same OS + browser + viewport every time** — pin the CI image (`mcr.microsoft.com/playwright:v1.61.0-noble`, rolling `:latest` unpublished) and **generate baselines inside that container** (a MacBook baseline vs Ubuntu runner = the #1 source of CI-only diffs; snapshot names encode platform: `…-chromium-linux.webp` so cross-OS never matches) · freeze the clock (`page.clock.setFixedTime`) · mask *only* volatile regions (timestamps, avatars — pink overlay means differences there can't fail; never mask the thing under test) · animations: assertion defaults already `disabled` + caret `hide` (finishes CSS/transitions/WAAPI — script-driven motion/video/live data still yours to stop) · seed identical data · **`toHaveScreenshot` waits for two identical consecutive captures** — a page that never settles times out, not diffs; no `waitForTimeout`, no `networkidle`.
2. **Update discipline:** intentional change → `npx playwright test --update-snapshots **changed**` (since 1.50 `all` rewrites everything — a laptop `all` run converts every baseline to macOS rendering) → **run updates in the CI container via a dispatch workflow, never locally** → baseline commit **in the same PR as the code**, reviewed like code (CODEOWNERS on the screenshots folder + required review = authors can't approve their own diffs) · baseline folder = generated code: CI-owned, PR-reviewed, never hand-edited · upload the HTML report as an artifact on failure.
3. **Approval workflow:** two-tier — auto-approve below a low threshold, human review above a higher one (approving *every* diff to unblock merges = drift + theatre; tie approvals to PR review for a trail) · cloud (Chromatic: branch-aware baselines, designer-facing review UI, axe on every snapshot, TurboSnap skips unaffected stories via dependency graph, diffThreshold .063 YIQ; Percy) vs self-hosted (Playwright/Vitest browser: free, in-repo binaries via Git LFS, you own consistency) · Chromatic extends rather than replaces Playwright (`@chromatic-com/playwright` takeSnapshot).
4. **Adoption path from zero:** **one page, one test, one baseline** — highest-traffic landing page, assertion green and *trusted* in CI first, then expand · add an aria snapshot beside every screenshot assertion from day one.

### Accessibility conformance reporting (VPAT/ACR for buyers)

The **VPAT** is ITI's free template; the filled-in result is an **ACR (accessibility conformance report)** — there is no "VPAT certification," **the product owner is liable for every claim**. Current: **VPAT 2.5Rev** (Apr 2025), four editions — **WCAG** (2.0/2.1/2.2 A+AA, optional AAA) · **508** (maps to WCAG 2.0 — what Section 508 incorporates; won't answer a buyer asking for 2.2) · **EU** (EN 301 549 — v4.1.1 moves to WCAG 2.2 AA but gains EU presumption only when cited in the Official Journal, expected Dec 16 2026; until then EU edition still reports v3.2.1/WCAG 2.1) · **INT** (all three combined). Pick the edition your buyer's regime demands.

1. **Conformance vocabulary (exactly these four):** **Supports** (no known defects or equivalent facilitation) · **Partially Supports** (some functionality fails) · **Does Not Support** (most fails) · **Not Applicable** (criterion irrelevant — note: WCAG itself treats absent features as "supported") · **Not Evaluated** allowed **only for AAA** — overusing it on A/AA rows (common in real ACRs) signals an incomplete audit to sophisticated buyers.
2. **The audit behind it:** automated tools catch **~30%** (mechanical: missing alt, contrast) — the report needs **manual AT testing**: keyboard-only, screen readers on real devices (VoiceOver/NVDA pairs are the standard evidence), zoom/reflow, voice control · **scope by unique template, not page count** (audit one of 1,000 blog posts — issues live in the template) · record tools+versions+browsers+AT in evaluation methods · gaps cluster in **new WCAG 2.2 criteria** (2.5.7 dragging, 2.4.11 focus obscured, 2.5.8 target size) — start with 2.0 core, work up · 4.1.1 Parsing: removed in 2.2 (drop from 2.2 tables; "Supports" when reporting 2.0/2.1).
3. **Lifecycle:** update on **release-changing-features**, after remediation+retest (watch a row move Partially→Supports), on new platform/app, on standard shifts, on template versions · **annual refresh minimum** (buyers treat >2 years as stale; NASA 508: "every time your product is changed") · publish-now-then-update if fix cycles run long (case pattern: audit → non-conformance → fix → retest → full AA) · **human-completed by someone who understands accessibility — not AI-pasted scanner output** (buyers explicitly discount unvalidated ACRs) · known issues can be transparent (public issue tracker) rather than hidden.
4. **Buyer-fit details:** state product **version + default configuration** (developer options can change the accessible experience) · scope boundaries in writing (third-party apps, OS surfaces) · pair the ACR with the audit report reference · enterprise vs state vs EU buyers hold different editions — ask which before writing.

## Checklists

- [ ] No raw hex/px in component code — semantic tokens only
- [ ] All states in Storybook, each with a story; snapshots tagged `visual` deliberately
- [ ] `play()` interaction tests on every interactive story; axe `test: 'error'` in CI
- [ ] Chromatic diff reviewed (TurboSnap on, externals declared)
- [ ] Motion tokens used; reduced variant present
- [ ] CLS-safe media; lazy libraries out of the critical bundle
- [ ] Semver + changelog decision made from the *consumer's* perspective
- [ ] Real content in stories (no lorem); both themes rendered

## Metrics

| Item | 2026 signal |
|---|---|
| Avg US base (design engineer) | ~$148,301 |
| JDs asking code prototyping / systems | ~82% / ~78% |
| Token adoption / with real pipeline | 84% / ~40% |
| axe auto-catch of WCAG issues | up to ~57% |
| TurboSnap snapshot savings | 60–90% |
| Home pages with WCAG violations | 94.8% |
| Ship-blocking a11y/visual defects | 0 unreviewed |

## Anti-patterns

- Screenshot-measuring handoffs; "dev mode" as the only spec.
- Parallel design and code component libraries.
- Tokens documented in Figma only (or code only) — no PR-synced source of truth.
- a11y addon left at default `'todo'` while believing CI gates it.
- Motion as ad-hoc one-off literals per screen.
- Deferring a11y to a post-launch audit; shipping AI-generated components without visual + a11y gates.
- One lockstep version number dragging majors through untouched packages.

## Gotchas

- Figma's DTCG export drops descriptions and still trails on composites — community plugins fill the gap; plan a px→rem transform (Figma import accepts px only).
- Storybook init writes `a11y: { test: 'todo' }` — change it or nothing fails.
- TurboSnap needs full git history (`fetch-depth: 0`) or it snapshots everything.
- A renamed prop is a breaking change to whatever calls it — version like a public SDK.

## Resources

- Figma Make / AI generator: https://www.figma.com/solutions/ai-design-generator/ · State of the Designer 2026: https://www.figma.com/resource-library/
- Figma Dev Mode, Code Connect, MCP: https://developers.figma.com
- Storybook accessibility pipeline: https://storybook.js.org/blog/the-accessibility-pipeline-for-frontend-teams/
- Chromatic (visual + a11y regression): https://www.chromatic.com · TurboSnap: https://www.chromatic.com/docs/turbosnap
- Style Dictionary v4 (DTCG): https://styledictionary.com · DTCG explainer: https://zeroheight.com/learn/the-design-tokens-spec-dtcg-explained/
- Tokens Studio: https://tokens.studio · Terrazzo: https://terrazzo.app
- shadcn/ui: https://ui.shadcn.com · Radix primitives: https://www.radix-ui.com/primitives
- React composition/patterns: https://react.dev/learn/describing-the-structure · React 19 `useId`/Context: https://react.dev/reference/react/useId
- APG (accessibility the component must own): https://www.w3.org/WAI/ARIA/apg/patterns/
- TypeScript discriminated unions: https://www.typescriptlang.org/docs/handbook/2/narrowing.html#discriminated-unions
- Storybook docs (Autodocs, writing docs): https://storybook.js.org/docs/writing-docs/autodocs · documenting a design system: https://storybook.js.org/blog/how-to-document-your-design-system-best-practices-tools/
- Zeroheight: https://zeroheight.com · GOV.UK component feedback pattern: https://design-system.service.gov.uk/components/
- Changesets: https://github.com/changesets/changesets · Turborepo: https://turborepo.com/docs · tsup: https://tsup.egoist.dev
- Vercel design-system template: https://vercel.com/templates/react/turborepo-design-system
- Chromatic docs: https://www.chromatic.com/docs · Storybook test runner: https://storybook.js.org/docs/weekly/test-runner · axe-core: https://github.com/dequelabs/axe-core
- Curtis, Contributions to Design Systems: https://eightshapes.com/nathan-curtis-contributions-to-design-systems/ · zeroheight Design Systems Report: https://zeroheight.com
- FTC dark-pattern cases: https://www.ftc.gov · DSA Art. 25: https://eur-lex.europa.eu/eli/reg/2022/2065/oj · IAPP dark patterns overview: https://iapp.org
- NN/g critique guidance: https://www.nngroup.com/articles/ux-critique/ · GOV.UK design critique (remote): https://designnotes.service.gov.uk
- Figma Dev Mode: https://help.figma.com/hc/en-us/articles/15023124644247 · Code Connect: https://help.figma.com/hc/en-us/articles/23920389749655 · Figma MCP: https://help.figma.com/hc/en-us/articles/32132100836119
- @axe-core/playwright: https://github.com/dequelabs/axe-core-npm · axe-core rules: https://dequeuniversity.com/rules/axe
- semver.org: https://semver.org · Changesets: https://github.com/changesets/changesets · DTCG spec: https://tr.designtokens.org/format/
- zeroheight Design Systems Report: https://www.zeroheight.com/blog · Figma, measuring design system value: https://help.figma.com/hc/en-us
- Playwright screenshot assertions: https://playwright.dev/docs/test-snapshots · Chromatic: https://www.chromatic.com
- ITI VPAT: https://www.itic.org/policy/accessibility/vpat · EN 301 549: https://www.etsi.org/deliver/etsi_en/301500_301599/301549/

## Deep reference

- `docs/liquid-glass-design-guide.md` — search: `token`, `design system`, `handoff`, `Storybook`, `component`, `APCA`, `OKLCH`, `visual regression`.
- Corpus blocks: Parts 1–140 (tokens/dark mode), 372–407 (components), 432–487 (engineering practices).
