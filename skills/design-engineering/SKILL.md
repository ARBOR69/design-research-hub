---
name: design-engineering
description: Load for design-to-code work — design tokens, component systems, prototyping in code, Figma↔code handoff, or operating as a design engineer.
---

# Design Engineering Skill

Distilled from the Liquid Glass corpus + 2026 design-engineering research (UIThings guide). Deep-reference the map at the end.

## Principles

1. **Tokens are the contract.** One source of truth for color/space/type/motion/radius; reference through `var()`/aliases only — raw values in components are debt. Prefer OKLCH for color space math; semantic layers (primitive → semantic → component).
2. **The prototype is the spec.** Interactive code prototypes beat static comps for anything with state or motion; Figma stays for exploration and system documentation, code becomes truth at the fidelity boundary. The 2026 market now asks for prototyping in code (~82% of UI/UX JDs).
3. **Design engineer's stack (2026 baseline):** React + Tailwind (or equivalent utility CSS), Storybook for component docs, Framer Motion or Motion for animation, Chromatic/visual regression for review. React Router → TanStack Router on the migration path.
4. **Contribution model:** designers open PRs against tokens/components with visual regression evidence; engineers review behavior, a11y, perf. One system, one repo lane — no parallel "design-only" component library that drifts.
5. **Handoff is continuous, not an event:** living storybook, annotated states, tokens versioned (semver on breaking token changes), changelog per release.
6. **Accessibility is a build gate:** axe/Lighthouse CI on every PR; keyboard path and focus order tested in the component, not deferred to a QA phase.
7. **Performance is a design constraint:** budget per route; the design engineer owns the CLS/LCP impact of their components (reserved space, font strategy, lazy media).
8. **Motion in the system:** durations/easings/distance as tokens; reduced-motion variants co-designed; springs tuned once per component class, reused.
9. **Hybrid hiring reality:** the role pays a premium when the person can ship code review-ready components *and* argue design rationale (US avg base ~$148k in 2026; Vercel/Linear-type orgs hire for both).
10. **AI-assisted loops:** spec-first, small diffs, visual regression before merge — the design engineer is the human in the loop for taste *and* correctness.

## Workflows

### Token change
1. Propose in the system repo with before/after visual diff.
2. Run contrast matrix (APCA) on affected semantic pairs.
3. Codemod consumers; bump semantic version if breaking.
4. Ship changelog entry with screenshots.

### Component PR
- Spec (states + behavior) → implement with tests → a11y gate (axe + keyboard) → visual regression → docs in Storybook → design review on the diff, not a separate file.

### Figma → code
1. Agree on fidelity boundary (what's exploration vs source of truth).
2. Export tokens (variables) — never measure pixels from screenshots.
3. Build in Storybook with real data shapes.
4. Design reviews the running story, signs off in the PR.

## Checklists

- [ ] No raw hex/px in component code — tokens only
- [ ] All states present in Storybook (8-state rule)
- [ ] axe clean; focus order verified; contrast APCA-checked
- [ ] Visual regression attached to the PR
- [ ] Motion tokens used; reduced variant present
- [ ] CLS-safe (media reserved) and lazy where appropriate
- [ ] Changelog + semver decision made
- [ ] Real content in stories (no lorem)

## Metrics

| Item | 2026 signal |
|---|---|
| Avg US base (design engineer) | ~$148,301 |
| JDs asking for code prototyping | ~82% |
| JDs asking for design systems | ~78% |
| Component a11y defects caught pre-merge | gate target: 0 ship-blocking |
| Visual regressions | 0 unreviewed |
| Token breaking changes | semver + codemod |

## Anti-patterns

- Screenshot-measuring handoffs; "dev mode" as the only spec.
- Parallel design and code component libraries.
- Tokens documented in Figma only, not in code (or vice versa).
- Motion specified as ad-hoc one-offs per screen.
- Deferring a11y to a post-launch audit.
- Shipping AI-generated components without visual + a11y gates.

## Deep reference

- `docs/liquid-glass-design-guide.md` — search: `token`, `design system`, `handoff`, `Storybook`, `component`, `APCA`, `OKLCH`, `visual regression`.
- Corpus blocks: Parts 1–140 (tokens/dark mode), 372–407 (components), 432–487 (engineering practices).
