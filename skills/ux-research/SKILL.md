---
name: ux-research
description: Load when planning or interpreting UX research — usability testing, heuristics reviews, behavioral design, survey/quant methods, or defining product metrics.
---

# UX Research Skill

Distilled from the Liquid Glass corpus (heuristics, behavioral laws, testing, measurement blocks). Deep-reference the map at the end.

## Principles

1. **Test the top task, not the whole product.** Usability benchmarks: 78% task success / 68% SUS / 5.5 time-on-task (mid-2025). Below 50% success = redesign; 50–70% = iterate; 80%+ = polish.
2. **Five users find ~85% of problems** — but recruit for the *job*, not demographics; add participants for quantitative claims, never for "more of the same problems."
3. **Heuristics in severity order:** visibility of status → match to real world → user control → consistency → error prevention → recognition over recall → efficiency → aesthetics → recovery → help. Score findings 0–4 with impact × frequency.
4. **Behavioral laws are priors, not laws:** Von Restorff (15–40% isolation lift), peak-end (r ≈ 0.581 on recall), goal-gradient/endowed progress (34% vs 19%), defaults (status quo dominates), scarcity (only when credible). Always validate locally — base rates shift by product.
5. **Separate attitudinal from behavioral:** what people say (surveys, interviews) ≠ what they do (analytics, task tests). Triangulate before deciding.
6. **Metrics must be defined before launch:** north-star → input metrics → guardrails. A/B tests need a pre-registered hypothesis, sample size math, and no peeking (≥48 h, dot-and-whisker intervals, not victory laps).
7. **Qual rigor:** affinity-map 20–30 cards before synthesizing; code transcripts with a shared scheme; report confidence and disconfirming evidence, not just highlights.
8. **Accessibility is research scope:** include AT users; four WCAG criteria (contrast, resize, reflow, zoom) are testable in any protocol.
9. **Service-quality measurement:** SLAs are promises (≥95% at p95), CSAT/NPS are outcomes — measure both, and attribute drops to specific journeys.
10. **Ethics:** consent, right to withdraw, no dark patterns in the study itself, fair incentives; report demographic mix honestly.

## Workflows

### Usability test (moderated, remote)
1. Write 3–5 top tasks as scenarios with success criteria (observable, not "likes it").
2. Script the warm-up; forbid coaching; probe with "what were you expecting?"
3. Run 5–8 per segment; log severity (0–4) per issue.
4. Synthesize: problem list ranked by severity × frequency; fixes with expected direction, not certainty.
5. Re-test the fixed flows; compare against baseline (78/68/5.5).

### Heuristic review
1. Two reviewers, independent pass with the 10 heuristics.
2. Severity score = frequency × impact × persistence (0–4).
3. Merge, dedupe, attach evidence (screenshot + quote).
4. Hand to design with the severity ladder; reserve P0 for control-loss/data-loss.

### Experiment
Hypothesis (falsifiable) → primary metric + guardrails → power analysis → randomize → run to plan (no peeking) → dot-and-whisker readout → ship / iterate / kill, with a written decision either way.

## Checklists

- [ ] Tasks written as observable success criteria
- [ ] Recruitment matches the job, not just personas
- [ ] Severity scores assigned by ≥1 reviewer
- [ ] Behavioral + attitudinal data both present
- [ ] Metric definitions frozen before the test/experiment
- [ ] Disconfirming evidence reported
- [ ] Accessibility tasks included
- [ ] Findings mapped to owners and next actions

## Metrics

| Method | Benchmark / rule |
|---|---|
| Task success | 78% mid-2025; <50% = redesign |
| SUS | 68 average |
| Time-on-task | 5.5 s median for familiar flows |
| Users per round | 5 → ~85% of problems |
| Peak-end (recall) | r ≈ 0.581 |
| Endowed progress | 34% vs 19% |
| Von Restorff lift | 15–40% |
| Settings adoption (d) | d = 0.68 for well-designed prefs |
| Experiment readout | dot-and-whisker, ≥48 h, pre-registered |
| SLA target | ≥95% within promised window (p95) |

## Anti-patterns

- "How would you use this?" instead of doing-the-task.
- Changing the test script mid-round to chase a hunch.
- Reporting only positive quotes; burying severity-4 issues.
- A/B testing a metric you didn't pre-register; peeking and shipping early.
- Confusing NPS with usability (they measure different things).
- Generic personas with no job context.

## Deep reference (`docs/liquid-glass-design-guide.md`)

Search: `usability`, `SUS`, `heuristic`, `Gestalt`, `law of proximity`, `peak-end`, `Von Restorff`, `A/B`, `sample size`, `survey`, `SLA`, `CSAT`, `HEART`, `CVR`.
Blocks: Parts 1–140 (heuristics/laws), 141–293 (behavior/psychology/measurement), 294–431 (vertical benchmarks).
