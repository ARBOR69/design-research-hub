---
name: design-engineering
description: "Load for design-to-code work — design tokens and DTCG pipelines, Figma↔code sync, component systems and governance, Storybook/Chromatic testing gates, prototyping in code, or operating as a design engineer. Use when the task mentions tokens, design systems, Storybook, handoff, or visual regression."
license: MIT
metadata:
  version: "2.0"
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

## Deep reference

- `docs/liquid-glass-design-guide.md` — search: `token`, `design system`, `handoff`, `Storybook`, `component`, `APCA`, `OKLCH`, `visual regression`.
- Corpus blocks: Parts 1–140 (tokens/dark mode), 372–407 (components), 432–487 (engineering practices).
