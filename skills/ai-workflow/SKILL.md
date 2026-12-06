---
name: ai-workflow
description: Load when doing AI-assisted development — spec-driven development, agent instructions hygiene, review loops, verification strategy, or structuring skills for AI agents.
---

# AI Workflow Skill

Distilled from the Liquid Glass corpus (engineering-practice blocks) + 2026 spec-driven-development research. Deep-reference the map at the end.

## Principles

1. **Spec first, code second (SDD).** Write the what/why/acceptance before the how. A good spec: <2,000 words, one file, machine-checkable acceptance criteria (EARS syntax: "WHEN X THEN Y SHALL Z"), one source of truth updated in the same PR as any behavior change. The 2026 industry correction: instruction bloat → hooks and enforcement (Thoughtworks Radar, Nov 2026).
2. **Agent instructions are contracts, not vibes.** Short imperative rules ("ALWAYS…", "NEVER…"), scope-limited to the repo, owned in version control, reviewed like code. The 7-part spec pattern: context, goal, constraints, interfaces, acceptance, out-of-scope, test plan.
3. **One task at a time.** Small diffs, single intent per change, no speculative refactors mixed with features — agents fail silently across wide diffs.
4. **Verification is the product.** Every AI change ships with: tests that would fail pre-change, type/lint gates, visual regression for UI, and a human reading the *diff* not the description. "Run it and see" beats "looks right."
5. **Enforcement over trust:** hooks (pre-commit/pre-push) that block policy violations — banned files, missing tests, secrets, unformatted output — because models drift under long sessions.
6. **Context curation beats prompt length:** give the model the right 5 files, not 500. Search the corpus/repo; don't paste everything. Keep a running decision log the agent appends to.
7. **Idempotent operations:** retries must be safe (same class of thinking as API idempotency keys — V4 UUID, 24h window). Make agent actions re-runnable.
8. **Kill-switches and observability:** feature-flag AI-generated paths like any risky deploy; log what the agent changed and why; postmortems within 24–48 h when it breaks.
9. **Security:** never send secrets to models; sanitize outputs; review generated code for injection and dependency risks; API keys copy-once, rotate on exposure.
10. **Skills > essays.** Structure knowledge as loadable skills (like this file): YAML frontmatter, principles → workflows → checklists → metrics → anti-patterns → deep reference. Agents execute structure better than prose.

## Workflows

### Spec-driven feature
1. Write the 7-part spec (<2,000 words); EARS acceptance criteria.
2. Get it approved *before* generation (human or reviewer agent).
3. Implement in small commits; each commit references a spec line.
4. Run gates: tests, types, lint, visual diff, a11y.
5. Update the spec in the same PR if behavior drifted — spec is never stale.

### Agent session hygiene
- Load only the relevant skill → plan → smallest diff → verify → append decisions to the log → stop. Never end a session mid-change without gates green.

### Reviewing AI output
1. Read the diff for correctness *and* taste (does it match the system?).
2. Check it against the spec's acceptance criteria line by line.
3. Run the verification that would catch a subtle break (not just "tests pass").
4. Reject scope creep — extra files = extra risk.

## Checklists

- [ ] Spec exists, <2,000 words, acceptance criteria machine-checkable
- [ ] One intent per diff; no mixed refactor + feature
- [ ] Tests would fail without the change
- [ ] Hooks blocked banned patterns before push
- [ ] Secrets absent from prompts, logs, and outputs
- [ ] Feature flag on risky paths; kill-switch tested
- [ ] Decision log updated; spec updated in the same PR
- [ ] Human read the diff, not just the summary

## Metrics

| Item | Target |
|---|---|
| Spec length | <2,000 words, single file |
| Diff size | reviewable in one sitting; one task |
| Gate coverage | tests + types + lint + (visual + a11y for UI) |
| Spec staleness | 0 — updated same PR as behavior change |
| Hook violations caught pre-push | 100% of policy breaches |
| Time-to-verify | minutes, not hours (else people skip it) |
| Postmortem window | 24–48 h |

## Anti-patterns

- Thousand-word instruction files nobody reads — replaced by enforced hooks.
- "Trust the model" with no test gate.
- Spec written after the code (or never).
- Wide "while we're here" diffs from agents.
- Pasting the entire repo into context instead of curation.
- Shipping generated code without a human diff review.
- Retry loops that aren't idempotent (double-charging, duplicate writes).

## Deep reference

- `docs/liquid-glass-design-guide.md` — search: `idempotency`, `feature flag`, `kill-switch`, `postmortem`, `code review`, `testing`, `technical debt`, `observability`.
- Corpus blocks: Parts 466–475 (API/engineering patterns), 476–487 (ops), plus this repo's `REPORT.md` §5 for the skill-to-corpus map.
