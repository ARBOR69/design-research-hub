---
name: ux-research
description: "Load when planning or interpreting UX research — usability testing, heuristic reviews, behavioral design, surveys, research operations and tooling, AI-assisted research, or defining product metrics. Use when the task mentions users, testing, interviews, A/B, SUS, or research methods."
license: MIT
metadata:
  version: "3.9"
  corpus: "liquid-glass-design-guide Parts 1-293, 432-487"
---

# UX Research Skill

Distilled from the Liquid Glass corpus (heuristics, behavioral laws, testing, measurement blocks) + 2026 research-ops landscape. Deep-reference the map at the end.

## Principles

1. **Test the top task, not the whole product.** Benchmarks: **78% task success / 68% SUS / 5.5 s time-on-task** (mid-2025). <50% success = redesign; 50–70% = iterate; 80%+ = polish. Several small rounds beat one big one (Nielsen).
2. **Five users find ~85% of problems** — recruit for the *job*, not demographics; add participants for quantitative claims, never for "more of the same problems."
3. **Heuristics in severity order:** visibility of status → match to real world → user control → consistency → error prevention → recognition over recall → efficiency → aesthetics → recovery → help. Score findings 0–4 (frequency × impact × persistence); two reviewers independently, then merge.
4. **Behavioral laws are priors, not laws:** Von Restorff (15–40%), peak-end (r ≈ 0.581), goal-gradient/endowed progress (34% vs 19%), defaults/status quo, credible scarcity. Validate locally — base rates shift by product.
5. **Separate attitudinal from behavioral:** what people say ≠ what they do. Triangulate survey + analytics + task observation before deciding.
6. **AI's honest 2026 role.** Researcher AI adoption jumped **+24 points in one year to 80%** (User Interviews, State of User Research 2025) — but NN/g is explicit: AI tools "are not actually watching" where users look or hover. **Do not let AI moderate usability tests that depend on behavioral observation.** Good AI uses: transcription, tagging, theme clustering, synthesis with links back to timestamped source, screener drafting, bias-flagging of leading questions, repository Q&A. Recruiting is reach-constrained, not intelligence-constrained — panel access matters more than AI there. Every AI-generated insight must be one click from its original quote/timestamp or stakeholders won't trust it.
7. **Research ops = repository first.** If findings die between studies, the constraint is storage, not methods. 2026 stack pattern: **one testing/recruiting platform + one repository.** Landscape snapshot: recruiting — User Interviews (~7.6M panel, PAYG ~$49/session, consumer ~$30–60, B2B $100–300), Respondent (B2B LinkedIn-verified), Prolific (~$8–15/participant, best for surveys/quant); testing — Maze (prototype tests, AI moderator, bias detection, free 1 study/mo → $99+), Lyssna (5-second/first-click/card sort/tree test), UserTesting (7M+ panel, 34 countries); repositories — Dovetail ($29/user/mo), Marvin (analysis-first, source-linked insights), Condens (~€15/mo, trains nothing on your data), Great Question (panel + repository, $129/seat). Verify pricing at purchase — it moves fast.
8. **Metrics must be defined before launch:** north-star → input metrics → guardrails. A/B tests need pre-registered hypothesis, sample-size math, no peeking (≥48 h, **dot-and-whisker** intervals, not victory laps).
9. **Qual rigor:** affinity-map 20–30 cards before synthesizing; shared coding scheme; report confidence *and* disconfirming evidence.
10. **Ethics:** consent, right to withdraw, no dark patterns in the study, fair incentives, honest demographic mix. Accessibility in scope — include AT users; the four WCAG testables (contrast, resize, reflow, zoom) fit any protocol.

## Workflows

### Usability test (moderated, remote)
1. 3–5 top tasks as scenarios with *observable* success criteria ("finds and changes notification settings", not "likes it").
2. Script warm-up; forbid coaching; probe "what were you expecting?"
3. 5–8 per segment; severity 0–4 per issue with evidence (screenshot + quote).
4. Synthesize: problems ranked severity × frequency; fixes with *expected direction*, not certainty.
5. Re-test fixed flows; compare against 78/68/5.5 baseline.

### Heuristic review
Two independent passes with the 10 heuristics → severity scores → merge/dedupe → attach evidence → hand off with the severity ladder; P0 reserved for control-loss/data-loss.

### Unmoderated / at-scale
Task-based prototype tests (Maze/Lyssna-style) for click paths, misclicks, completion, time-on-task — AI summarizes, a human watches the sessions that matter. Never let AI stand in for behavioral observation on the critical flows.

### Experiment
Hypothesis (falsifiable) → primary metric + guardrails → power analysis → randomize → run to plan (no peeking) → dot-and-whisker readout → ship / iterate / kill with a written decision either way.

### Product analytics & instrumentation review

1. **One North Star** that measures *value received*, not activity — it must be able to **fall** (total signups can only rise = vanity in a crown), move week-over-week, and be hard to game. Not DAU, not revenue (those are outputs). Decompose into **3–5 input metrics** (the levers) + 3–5 **guardrails/counter-metrics**. Metric tree: NS → inputs → drivers (3–5 each).
2. **Event taxonomy decides whether any chart is honest.** `entity_action` past-tense fixed strings — *never* dynamically generated names (interpolating a user ID into an event name creates an unbounded namespace). One convention everywhere (`checkout_completed`, not `SignUp`/`sign_up`/`user_signed_up`). **Detail lives in properties, not names** — one `purchase_completed` with amount/currency/item beats twenty purchase events. Sizing: **10–200 event types, ≤20 properties each** (Amplitude guidance). Every event carries the five standard attrs: user_id, account_id, timestamp, session_id, platform.
3. **Capture model:** autocapture for baseline + hand-instrument the **10–20 core KPIs server-side**; different names for client vs backend events (PostHog) to avoid double-counting; `identify()` at first load *and* after login — skip either and users fragment.
4. **Intent events** capture attempts (`share_attempted` with `success:false`) — attempt→completion gaps run **15–40%** and are invisible if you only track success. **TTFV/activation event**: atomic, leadership-defined (not engineer's judgment), carries `days_since_signup`, last step of the activation funnel.
5. **Living tracking plan / event registry:** name, description, entity+action, schema, owner, added date. Audit quarterly: pull 30-day inventory (events fired ≥10×), flag PII in properties, naming drift, duplicates, undocumented events, and gaps — remediation backlog with owners.
6. **Funnel drop playbook:** decompose *which step* → segment *who* → cross-check *is it a new cohort* → test hypotheses, don't guess. Largest single drop = where to focus first.

### Survey design (CSAT / NPS / CES)

| | CSAT | NPS | CES |
|---|---|---|---|
| Question | "How satisfied with **this** interaction?" | "How likely to recommend us?" | "How easy was it to do X?" |
| Scale | 1–5 | 0–10 | 1–7 |
| Moment | Immediately after an event (within ~60 min) | Quarterly relationship / 30–60 d pre-renewal | Right after a task (support, onboarding, checkout) |
| Formula | (4s+5s)/all × 100 | %promoters(9–10) − %detractors(0–6) | mean or easy-share — **state which** |
| Best at | Which touchpoint is weak | Trajectory + verbatims | Predicting friction/churn |

1. **Trigger at the outcome moment, not the calendar:** ticket resolved → CSAT/CES; onboarding milestone → CES; relationship NPS quarterly or pre-renewal. Never survey the same customer with all three inside 30 days; suppress repeats (e.g., 14-day window for CES).
2. **One rating question first** — every required field before the score suppresses completion; open-text "why" *after*, optional (10–30% response, but the themes often beat the number).
3. **Wording is measurement:** neutral not leading ("How satisfied…" not "How much did you enjoy…"); never double-barreled ("fast *and* accurate?" → answer is "fast but wrong" → one number can't express it → they guess). Pew: small wording changes move responses — keep wording/scale **frozen** across time or run both and disclose.
4. **Disclose the recipe:** scale, labels, top-box rule, denominator, exclusions, n and response rate. A score without n is unreadable (9 @ 89% ≠ 900 @ 71%). **Rising score + falling response rate = warning, not win** — at 5–15% response rates the quiet middle (where churn lives) is invisible; assume true satisfaction sits below measured.
5. **Benchmarks are orientation, not targets:** match metric definition → population/event → design/field period *before* comparing; internal trend by touchpoint beats any industry average. Don't convert a 1–7 CES to 1–5 and call it comparable; don't compare relationship NPS to post-ticket NPS unlabeled.

### Experiment statistics rigor (why tests lie)

1. **Plan once, look once — or use sequential boundaries.** The p<0.05 guarantee assumes fixed sample size decided in advance, one look at the end. **Naive daily peeking inflates false positives from ~5% to 19–24%** (10–20 looks): a team shipping the first green morning is wrong ~1 time in 4 while believing 1-in-20. Fixes: **O'Brien-Fleming** boundaries (very strict early, ~1.96 at the end — keeps Type-I at ~5% with almost no power loss: 76.0% vs 77.6% fixed) · **Pocock** (constant stricter threshold, simpler, gives up more power) · **always-valid/mSPRT p-values** for continuous monitoring · Bonferroni safe but conservative (2.2% FP, power crushed to ~52%).
2. **Power/sample size before launch:** `n ≈ 2(z_α+z_β)²·p(1−p)/d²` — 10% baseline detecting +2 pts needs ~3,528/arm; +1 pt needs ~14,112/arm. Halving interval width costs **4×** the sample.
3. **SRM check always:** a planned 50/50 landing at 50,800/49,200 gives p=4e-7 — assignment or logging is broken; results are untrustworthy regardless of the metric p-value. Run it before reading any effect.
4. **Multiple comparisons:** 10 independent metrics at α=0.05 → **40% chance of ≥1 false win**. Pre-register the primary metric; treat the rest as guardrails/directional.
5. **CUPED** (pre-experiment covariate): `Y' = Y − θ(X − X̄)` with X = same user's pre-period value; variance shrinks by **(1−ρ²)** — ρ=0.7 → ~51% less variance (halves required sample); ρ<0.3 → not worth it. New users/new metrics get nothing. **Commit to adjusted or unadjusted reporting before the test starts** (choosing after inflates false positives); fit θ pooled across arms.
6. **Decision hygiene:** dot-and-whisker intervals not victory laps · no peeking-then-extending · report n and duration alongside effect · every experiment ends in a written ship/iterate/kill decision either way.

### Card sort → tree test (IA validation loop)

1. **Sequence is mandatory:** open card sort (learn how users *group and name*) → draft IA from their clusters **and their vocabulary** (that's your nav labels) → tree test the draft (findability) → iterate. Tree-testing before sorting tests a designer's assumption, and when it fails you can't tell labels from structure. Skip sorting only if a stable IA exists and the question is purely "can they find X here?"
2. **Card sort specs:** open = 15–30 participants (Tullis & Wood: 20–30 ≈ hundreds); closed needs 30–50 for meaningful agreement (and only *after* labels are validated — jargon labels make agreement data garbage); **30–60 cards** (fatigue degrades sharply past 60–80 — run multiple smaller sorts instead); 15–45 min sessions. Outputs: **similarity matrix** (≥70% co-occurrence = strong association), **dendrogram** (cut-threshold judgement call), standardization grid for closed sorts.
3. **Tree test specs:** text-only tree (no visual bias), 3–4 levels max, **5–10 tasks** written as goals in neutral language that doesn't echo category names, randomize order, run 5–7 days. **~50 participants** for quantitative confidence (20 for a directional first pass); metrics = **success rate, directness, first-click, time**. First click correlates 2–3× with task success (Bailey & Wolfson) — if 60% click the wrong branch first, that *label* is the bug.
4. **Readout thresholds:** success 85%+ leave alone · 70–84% check the path map · 50–69% reorganize/relabel · <50% move the item branches entirely · directness target **75%+** (high success + low directness = users arriving, not confidently) · successful tasks within 2–3 min.
5. **Keep it honest:** test the *current* structure first for a benchmark; tree scores always run lower than live-site performance (no visual cues) — compare deltas, not absolutes; re-test every 6–12 months or after big content adds to catch **structural drift**. Tools: Optimal Workshop (OptimalSort/Treejack), Lyssna, UXtweak, Maze/Useberry — verify current pricing.

### Diary study (longitudinal field capture)

Participants log experiences **as they happen** over days/weeks — the core advantage is temporal: no reconstructed narratives, you capture the 11 PM frustration and its trigger. Use when the question is *"how does X change over time"* (habit formation, abandonment, contextual triggers, workaround development) and single-session methods would only get sanitized recall.

1. **Design:** one narrow longitudinal question (max 3–4 per study) · duration **7 days minimum / 14 days standard** (weekly cycles need two loops; >21 days = meaningful dropout and a atypical survivor sample; >28 = diminishing returns) · protocol: **signal-contingent** (random prompts, catches behavior as it happens), **event-contingent** (log when X occurs — best for triggers, needs diligence), or **interval-contingent** (every 2–3 days, lowest burden) · each entry **2–5 minutes**, structured prompts (ambiguity = mid-study dropout) with 1 open question.
2. **Recruit:** **8–20 participants** to thematic saturation (each yields many entries — a 14-day × 15 people × 2/day = **420 data points** before coding) · screen for self-documentation ability and genuine engagement · **over-recruit 25–30%** (attrition 15–30%, hardest weeks: entry fatigue after week one; incentives 2–3× a single session, reward *consistency* not volume).
3. **Run with active engagement:** review entries **daily** (catch one-line-response streaks in week one, probe while fresh) · multiple formats (text/voice/video) · push reminders · mid-study check-ins. Low-effort entries silently poison every theme they touch.
4. **Analyze:** **within-person first** (build timelines, spot shifts), then cross-person · entries are **nested** — treat them as independent and your standard errors are wrong (multilevel/HLM is the standard) · check timestamps for backfilling · watch **reactivity** (monitoring changes behavior) · present as narratives, not bullets. Total timeline: 3–5 weeks minimum (you can't compress the observation window).
5. **Pair it:** diary captures *what* happened in the moment → **follow-up longitudinal interviews** probe *why* (the hybrid = least speculative interpretation, highest cost — reserve for high-stakes domains: healthcare, enterprise adoption, competitive consumer markets).

### AI-moderated testing & AI synthesis (trust boundaries)

AI moderation = **faster facilitation, not a replacement for researcher judgment**. Evidence: CHI 2026 RCT (n=60) found *no significant difference* in task performance/verbalization vs human moderators but **lower social perception** of the AI; an IJHCI study found GPT-4 follow-ups **elaborated existing findings but revealed fewer new issues**. Baymard's ChatGPT-4 audit of 12 pages: **80.1% false positives, 19.9% accuracy, 14.1% of issues found** vs a human expert.

1. **Use AI moderation for:** structured task studies with clear success states (checkout, signup, settings) · pilots (script/task wording before booking expensive moderated sessions) · larger samples of a *known* problem · repeated benchmarks across releases with fixed prompts. **Do not use for:** foundational/discovery research (AI probes surface fewer new issues) · sensitive topics (health/money/identity — lower social perception matters) · high-stakes decisions (pricing, positioning) · accessibility research (AT users need an adaptive human) · complex tasks needing real-time confusion diagnosis.
2. **Setup:** informed consent must disclose AI moderation · write a **probe guide** (follow-ups you'd ask + conditions + what's off-limits: no leading, no suggesting answers, no explaining the interface) · tighten the screener for real context · run a pilot and **score probes**: relevance, neutrality ("What did you expect to happen?" not "Was that button confusing?"), timing, novelty, restraint, task integrity — if probes are leading/repetitive, fix the guide before launch.
3. **Synthesis trust rules:** AI **summarizes, does not verify** — a 40-transcript summary can be confident garbage (hallucinated theme from 3 ambiguous quotes → product brief) · demand **citation transparency**: every finding linked to source quotes + timestamps (table stakes in 2026; unlinked confident summaries = illusion of rigor) · **spot-check**: import your messiest real data, pull 20 findings, trace them to recordings · **read raw sessions, not just summaries** · watch false confidence (misread themes, one vocal participant overrepresented).
4. **Benchmark AI properly (Nielsen's framework):** gold standard from **≥10 human UX experts + ≥20 test participants**; score finding validity, severity-prioritization accuracy, actionability, false-positive rate. AI personas show ~75–92% attitudinal/theme alignment in paired studies but **systematically underestimate cognitive load and frustration** — affective fidelity is the gap. Audit every AI touchpoint in your workflow: if output has no validation step, that's priority one.

### Research repository (make findings reusable)

One place to store, tag, search, share research so the org reuses it instead of re-running studies. **The habit matters more than the tool**: NN/g's survey found only **9% of repositories "mature and thriving," 11% stagnant/forgotten** — most had **no owner**.

1. **Structure (three layers):** *Projects* (each study: raw data + synthesis) → *Insights* (discrete findings: "Users don't understand Save vs Publish") → *Evidence* (quotes, clips, survey rows — every insight **one click** from its source; a theme you can't trace to a quote won't survive stakeholder review — 91% of researchers already distrust unverified AI output).
2. **Tag by decisions, not abstract taxonomy:** product area (onboarding, checkout), user type, method, theme — approved vocabulary defined upfront, **controlled** (free tagging breeds "onboarding"/"Onboarding"/"new user flow" as four tags), reviewed quarterly (retire unused, merge duplicates). Start with the questions people actually ask (pricing, churn).
3. **Tool classes (verify current pricing):** *Dovetail* — category leader, deep tagging/enterprise taxonomy, import-only passive storage, per-seat (~$4.8k/yr platform + 5 users entry; AI credits) · *Condens/Marvin* — smaller teams, AI-assisted tagging, free tiers · *EnjoyHQ* — aggregating scattered feedback (tickets/surveys) · *Notion/Airtable* — DIY, zero research features but "10 well-tagged insights beats an elaborate setup nobody maintains" · *self-filling AI-interview platforms* — capture built in (verify claims). Selection criteria: search by keyword/segment/theme in seconds, AI suggestions **clickable to source**, integrations (Zoom→repo, repo→Jira/Slack/Figma), **free viewers** (non-researchers must read without a paid seat), privacy/access by project.
4. **Operating rules:** give it a **named owner** · templates (research brief, interview notes, insight report with confidence level) · weekly digest in Slack (visibility without proactive checking) · make reading free and link findings where people already work · tag stakeholders directly on relevant insights · **quarterly review** · democratization reality check: 71% of non-researchers already do research — enable with guardrails, not prohibition.
5. **Staleness defense:** import-only repos rot when the feeder gets busy — pair with capture (auto-import from calls, connectors from Intercom/Zendesk/app-store reviews) or accept the decay explicitly.

### Usability benchmarks: SUS vs UMUX-Lite (+ when a number lies)

**SUS** (10 items, 5-point, even items reverse-scored): the industry standard — average **~68**, scores are *not* percentages, adjective bands run Poor (25–39) → Best imaginable (85+). Treat it as **unidimensional** — drop the old "learnability subscale" (items 4/10): factor analyses showed the splits tracked item *tone*, not constructs (Sauro/Lewis). Dropping any single item changes the mean by <1 point if you adjust the multiplier to 100/36.

**UMUX-Lite** (2 items, 7-point): *"capabilities meet my requirements"* + *"easy to use"* — reliability .82–.83, r≈.81–.83 with SUS, mean gap **−0.4 points across 16 comparisons** (Lah/Lewis/Šumak 2020). Score: `((item1 + item2 − 2) × 100)/12`. **Use when:** intercepts, tracking studies, embedding a usability check in another survey (length is the cost), or when you want usefulness and ease as *separate* item signals (report both item means — high ease/low capability tells a product story the composite hides). **Use SUS when:** existing org history, formal summative eval, need the precision. **Use SEQ** (single post-task item) for *task-level*, not product-level, measures.

1. **The traps:** the original **UMUX-Lite→SUS regression is retired** — its own authors found it "seriously underestimates SUS at higher usability" — use plain interpolation and report it *as* "UMUX-Lite score", never as a SUS number · UMUX-Lite measures **perceived** usability — ask after real use (post-session, post-onboarding), not from five-minute signups · 2 items **cannot diagnose** anything — the score says "how usable it feels"; qualitative/task testing says why.
2. **Pair numbers with severity:** benchmark (SUS/UMUX-Lite trend) → task metrics (SEQ per task, success rate) → **problem severity** for prioritization: frequency × impact × persistence (how many hit it, how hard it blocks, does it recur) — a 100% × blocks-everyone × recurring issue outranks a 10% annoyance regardless of SUS delta. Report **n, method, and who** with every score (a bare "SUS 74" in a deck is unauditable).
3. **Cadence:** same instrument + same recruit profile quarter over quarter (scores are only comparable under stable conditions); benchmark against the ~68 SUS norm *loosely* — internal trends beat external absolutes.

### Participant recruitment & incentives (quality is a design problem)

Sample-size anchors: qualitative usability **5 per user group per round** (+20% for no-shows) · unmoderated qualitative **20+** (sessions vary more without a moderator) · quantitative task success **~40** (30 if you accept imprecision) · surveys **100** (±10 pp at 95%) / **400** (±5).

1. **Screeners (5–10 questions, never reveal which answer qualifies):** ask **past behavior**, not identity or intentions · **multi-select, never yes/no** (yes/no gives the answer away) · **plant a fake option** (Pew 2026: 6% claimed to use a nonexistent platform) · exclude UX/marketing/IT professionals for *typical-user* studies (they review like experts) · front-load the hardest disqualifiers; **qualification rate 15–40% healthy for B2B** (>60% = too permissive, <10% = targeting/structure problem).
2. **Incentive bands (US remote, verify market):** unmoderated usability 15–30 min **$20–40** (B2B $50–100) · moderated 60 min **$75–150** (B2B $200–500) · 90 min $125–200 · diary study $100–200 total (B2B $300–500) · minimum ~$10–15 even for 10-minute tasks. Pay for effort **and audience rarity**; underpay → slow recruitment + no-shows, overpay → "will say anything to qualify." Data: **$160/hr ≈1% no-show vs $60/hr ≈45%**; pay incentives **within 24–48 h** for best feedback and re-enlistment. Budget the *policy*: floaters (seated-eligible, not seated) should still be paid (NN/g), no-show/late-cancel terms written into the invite **before** recruiting; over-recruit ~19% for screening failures + no-shows combined (MeasuringU across ~14k studies).
3. **Fraud defense (infrastructure, not a checkbox):** 4–7% of panel participants are bogus; usable online-survey responses have fallen toward 10% in places. Signs & catches: over-qualify-everything → fake option + consistency checks · speeders (15-min test in 3 min) → minimum-time flags + tasks needing real effort · bots → platform detection · **AI-generated answers** (polished, balanced, no personal detail) → ask for specific personal experiences. Provider questions: are duplicate-IP/fingerprint/consistency/speed traps **on by default every study**, repeat-offender DB, identity verification for video sessions? Cap participation (3 studies/month kills professional survey-takers). **Pre-agree the exclusion threshold before launch** — never decide low-effort exclusions under deadline pressure.
4. **Panel ops:** build your own (import contacts, self-recruit opt-ins, segment, re-engage with findings-back) for repeat audiences; screen for self-documentation ability for diary/qual work; B2B screeners stay short (open-ended questions kill completion with professionals).

### Onboarding activation & time-to-value (instrument before redesign)

**Definition hygiene first:** pick **one value event** (the in-product action correlating most with day-30/90 retention — second seat invited, first report generated, first pipeline action) · **one activation window** (7 days PLG self-serve, 14 B2B, 30 only for long deployments) · **denominator = email-verified signups, not visitors** · segment by acquisition source from day one (rates differ 2–3× across organic/paid/referral — aggregate reporting hides where the problem is) · validate the aha moment by experiment (guided-to-action cohort must retain better at 30/60/90 — if curves converge, it wasn't the moment).

1. **Benchmarks (context, not targets):** median activation **~25–36%** across SaaS (B2B enterprise 40–60%, consumer 25–35%, free mobile 20–30%) · TTV medians by ARR band: **<$5K ≈11 min**, $5–25K ≈2.4 d, $25–100K ≈9 d, $100K+ ≈23 d (enterprise bounded by procurement — run security review *in parallel*, not after) · **7%+ of cohort returning day 7 = top quartile activation** (Amplitude; enterprise median 2.1% vs top-decile 12.4%) · category spread is an order of magnitude (AI/ML 54.8% vs FinTech 5% — verification gates, not GTM).
2. **Flow design:** **3–7 core steps** to the aha moment, everything else deferred to a post-activation sequence (progressive disclosure cuts task time 20–40%; >20-step flows lose 30–50% completion; each extra field −5–7%) · **first value within the session** (top-quartile teams target session-1 and use the 7-day window only for reporting) · role-based branching: 2–3 questions at signup → role-specific checklist/templates (one flow for all roles = confusion per 450+ project analyses) · audit every pre-value screen — delete what doesn't contribute to the aha moment · empty states and first login are onboarding surfaces (see ui-design) · AI-native/conversational onboarding showed **3.2× median activation lift vs tour-based** in within-product A/Bs (tooltips/modal/checklists as the control).
3. **Instrument & iterate:** event-track every step; compute **median TTV by persona** with a quarterly target · flag any step with **>30% drop-off** · support-ticket rate in first 7 days (progressive disclosure implementations report −35%) · activation **by segment** (signup source, plan, persona) · A/B the highest-drop-off step only · capture **stated intent at signup** (one open-text/conversational question — "What are you trying to do?") — it powers branched first-run, re-engagement, and CSM routing · conversational engagement signals trigger human escalation, not signup attributes.

### Research synthesis: affinity mapping vs thematic analysis

**Pick by stakes:** affinity mapping (KJ method, 1960s) = bottom-up, collaborative, hours — best for 3–15 participants' notes and live team sense-making; **thematic analysis** (Braun & Clarke's six phases: familiarize → code → build themes → review → define → report) = iterative codebook, audit trail — for solo analysts, larger datasets, or anything facing **regulatory/academic scrutiny**. Both inductive by default; labels come last.

1. **Affinity session protocol:** atomic notes only (one observation each — "kept going back" blends observation+interpretation) · **5–10 notes per participant**, expect 25–50+ for five participants (<20 = trivial clustering, >80 in one group = split) · 90–120 min for 40–60 notes with 3–4 people: **dump silently in parallel** (disagreements surface later, not during) → cluster → draft headers **in the data's language** ("Price verification before action" — grounded; "Trust issues" — interpretation, banned at this stage) → second-order themes (max 3 levels: notes → clusters → themes) → **challenge round** ("why this note here and not there?" merge/split/stabilize) → photograph + **assign a write-up owner the same day** (the map degrades once people leave). Finished = no remaining note changes cluster meaning + every cluster has one agreed sentence + hierarchy reflects data not the team's priors.
2. **Thematic discipline:** code every passage bearing on the question, **keep every code attached to its quote** (a detached theme = opinion with a research-shaped label) · code the *meaning* not the words (two phrasings of the same problem = same code) · first pass inclusive, multiple codes per segment allowed · candidate themes 8–15 → test each two ways (do the extracts actually support it? does it hold across participants or just one vivid interview?) → each theme gets a 100–200-word definition (what it captures, what it excludes, why it matters) · **theme statement = a claim** ("Ops leads rebuild the weekly report because in-app numbers lag — 5 of 8"), not a topic label ("Reporting friction").
3. **Weighing evidence:** **frequency ≠ severity** (five notes of complete task failure > twenty of mild friction; one enterprise champion's dealbreaker can outweigh three mild complaints) · include a **negative/contradictory case per major theme** · avoid "73% felt" quasi-quantification unless the design supports counting · saturation is the signal (new interviews stop producing new codes; ~5–8 within a segment, 12–15 across) · **single-instance observations are anecdotes, not themes**.
4. **AI-assisted synthesis (2026 reality):** model-drafted themes look polished while **smoothing over disagreement** — treat output as a draft to interrogate: every proposed theme passes the same rubric and shows its negative cases · **human owns quote selection** (that's where bias hides — vivid over-sampled, boundary cases missed) · check prevalence claims against the actual corpus. Cost check: a 20-interview manual study ≈60–100 hours across the six phases — plan it.

### Survey design (wording bias is data corruption)

Gate first: **every question must map to a decision** — if no answer changes a decision, cut it (<15 questions; attention is the scarce resource). Then fix at two levels: question wording, then structure.

1. **Wording failures (with the neutral rewrite):** **Leading** — evaluative language in the stem ("How much did you enjoy…?") → strip adjectives (excellent/innovative/helpful), move judgment into balanced options ("How would you rate…") · **Double-barrelled** — any "and" in the stem is a warning ("speed *and* reliability" = no valid answer for fast-but-unreliable) → split · **Assumed behavior** — filter first ("Do you use X? Yes/No/Not sure") then route · **Loaded/premise** — establish the premise as a filter before the follow-up · **Vague quantifiers** — "usually" invites guesswork → concrete recall window ("in the past 7 days…"); past behavior beats hypotheticals ("would you pay" measures optimism) · **Jargon** — respondent's language, not internal feature names.
2. **Scale hygiene:** 5-point sufficient for most UX, 7-point when fine gradations matter (Krosnick & Fabrigar) · **bipolar & balanced** (equal positive/negative options — "Somatisfied→Extremely satisfied" with no dissatisfied end is structurally leading) · **label every point with words** (numbers mean different things to different people) · keep direction consistent through the survey (mid-survey flips manufacture autopilot noise) · neutral midpoint stays for genuine neutrality, removed only for deliberate forced choice (tell respondents) · prefer **item-specific scales** ("How easy was it to…" easy→difficult) over long agree/disagree batteries (acquiescence hits **10–40% of respondents**; reverse-coded items expose straight-liners) · matrix rows ≤5–7, randomize item order.
3. **Order effects:** **general before specific** (satisfaction-after-five-frustration-questions sags — Pew measured a 10-pt shift from ordering alone) · sensitive + demographics last (trust/momentum) · randomize arbitrary option lists (primacy/recency — top and bottom options over-selected) · screeners must not signal the qualifying answer ("at least once a month" ≫ "regularly…to manage your budget").
4. **Test before launch:** **cognitive interview** with 5–10 respondents thinking aloud — the single most reliable bias detector ("Did this feel like there was a right answer?" = leading) → **pilot** with 50–100 from the target population, analyzed like a real wave (watch: near-zero variance = non-discriminating, high N/A = wrong audience, odd distributions) · a single word can move distributions 20+ pts (POQ "forbid" vs "not allow") — treat wording as measurement instrument.

### Research ethics & consent (GDPR-grade by default)

Every recording (face, voice, screen), interview note, survey response, card-sort ID = **personal data**; health/religion/politics/sexuality mentions = **special category** with stricter rules. Lawful basis for UX research: **explicit consent** Art. 6(1)(a) (cleanest) or legitimate interest 6(1)(f) — pre-checked boxes and bundled participation agreements **do not qualify**.

1. **Valid consent = freely given, specific, informed, unambiguous, withdrawable:** granular separate consents — participation / recording / sharing with stakeholders / future use — each **unchecked by default, independently selectable** (no "consent to all" for essentials) · plain-language disclosure: each data type collected, who accesses it, EU/EEA transfers + safeguards, **retention period stated at collection** ("90 days after study completion"), security, rights · **withdrawal as easy as giving** (method in the form, processed ≤30 days, deletion across *all* systems) · consent record **stored outside the recording** (verbal "okay if I record?" inside the session file is unevidenced later — and can't survive a deletion request).
2. **Data lifecycle:** data minimization — collect only what the stated purpose needs, use only for that purpose · **hierarchy: anonymize → pseudonymize → identifiable only when strictly necessary** (anonymized = out of GDPR scope; pseudonymized = still personal data, key held separately) · retention: define + communicate + enforce (typical UX: 30–90 days raw recordings, 1–2 years anonymized findings — then delete) · **erasure is the operationally hardest right**: maintain a participant→locations map (video platform, transcription service, analysis tool, cloud, local files, email attachments) and delete within 30 days + confirm + document · also: access, rectification, portability, objection — with a contact path.
3. **Re-identification traps:** clip tags ("P3 at 4:32") re-identify even after transcript anonymization · demographics + role + behavior signals identify individuals in **small B2B pools** — aggregate before sharing · anonymize *in findings*, accept that raw data is pseudonymized at best · secondary/future use needs its own explicit consent (or broad/dynamic consent for research programs — EDPB Guidelines 1/2026: broad consent allowed within a defined research area *if* the subject would reasonably expect that use + ethical safeguards; dynamic consent per-project is "often appropriate" for ongoing studies; **withdrawal has no research exemption** — delete straight away to keep processing).
4. **Ops hygiene:** written record of processing activities (purpose, data categories, recipients, transfers, retention, security — inability to produce it is itself a violation) · GDPR consent ≠ research-ethics consent (they coexist but must be distinguishably asked) · notify on material changes (new partners, purpose shifts, retention extensions) · EU projects: check Horizon/ethics-board requirements alongside GDPR.

### Usability benchmarking (the big three: completion, SEQ, time)

A number without comparison says nothing — "72% success" only means something against an earlier version, another task, or a benchmark. Anchor values (MeasuringU, 1,189 tasks/115 tests): **average task completion 78%** · **average SEQ 5.5** · **SUS average 68** (top 10% ≥80.3) · SUM average 65%.

1. **Task completion:** binary 1/0 coded against **objective criteria defined before the test** (not self-report; criteria take iteration to get right) · context rules: high-stakes (data/money/life) → 100% required; ≥90% covers top 30% of tasks · **small-n honesty**: 10/10 successes = 95% CI [75%, 100%] of the population — say "four of five managed it," not "80%" (NN/g: CIs only get meaningful ~n=40; qualitative rounds still n=5/group).
2. **SEQ (Single Ease Question):** one item, **1 (Very Difficult) → 7 (Very Easy)**, endpoints labeled only, polarity never reversed (breaks benchmark comparison) · **administer immediately after each task** (succeeded or failed — no rationalization window; help requested = failure, move on) · interpretation bands: **6.5+ top-decile · 5.6–6.4 above average · 5.3–5.5 population average · 4.5–5.2 investigate · <4.5 bottom-decile/emergency** (note: real average sits *above* the scale midpoint 4 — 7-point scales cluster positive; midpoint 4 ≈ 25th percentile) · n≥10–12 per task (8 directional, 30+ for benchmarking) · report mean + 95% CI + % below 5; rank tasks by mean SEQ for friction hotspots; pair with completion for triangulation; add "What made it feel that way?" for the *why*.
3. **Time on task:** timing = after task-reading through completion · **separate successes from failures** (an 8-minute give-up is unsuccessful, not slow) · times are skewed (2–10× spread) → **transform before means/CIs** · only compare across identically-configured tests (think-aloud slows everything) · best against a competitive task or external bar.
4. **Study-level pairing:** SUS (or UX-Lite for usefulness+ease in fewer items) at session end — **SUS is not a percentage**, ×2.5 scoring · grade table: 80≈A−/88th pct, 68=C/50th, 55=D/20th · choose by job: draft/prototype → qualitative n=5 + SEQ per task (no percentages) · A/B two versions → completion+time+SUS with adequate n per arm (unmoderated 40/arm style) · benchmark over time → same tasks, same protocol, same populations, or the trend is noise.

### Eye tracking (what it measures — and its hard limit)

**It tells you what users looked at, never *why*.** Long fixations = engagement *or* confusion — only the user can say. Pair every heatmap with session recordings or follow-up interviews.

1. **Vocabulary & metrics:** **fixations** (pauses that process — count/duration) vs **saccades** (jumps — the path) · **TTFF** (time-to-first-fixation — a CTA nobody fixates for seconds is a *visibility* problem) · **dwell time** (longer ≠ better) · **AOIs** (define regions: titles, price, CTA) · **scanpaths/gaze plots** (per-user order) vs heatmaps (aggregate) · mouse position correlates with gaze within ~100 px in ~70% of time (Chen/Anderson/Sohn; confirmed by Google & Microsoft) — a cheap proxy when hardware isn't available.
2. **Documented patterns (use as priors, not laws):** **F-pattern** on text-heavy pages (full first line → shorter second → left-edge scan; alive on desktop *and* mobile; applies to the **content area**, not nav rails) · **layer-cake** (headings only, body skipped) · **Z-pattern** (low-text landing pages) · **spotted** (numbers/bold/faces only) · **banner blindness** (ad-shaped regions ignored even when useful) · **fold fixation** (sharp drop at fold, recovers as users scroll to chosen content; ~84% of viewing time above fold) · **top-left start, left-column bias** (sidebar = hiding important content) · mobile scanning = **"I-shaped"** (single vertical center scan with brief fixations on high-contrast anchors) · commerce specifics: first ~5 words of a title capture ~80% of title fixations; price fixates ~3.2×/view (reference point); bullets 4–5 invisible on heatmaps.
3. **Study design:** hardware IR lab = gold standard (calibration per participant, expensive, small n) · webcam-based = aggregate heatmaps/AOI comparisons at scale, weak on fine scanpaths · define AOIs + hypotheses *before* data (TTFF on CTA, coverage of key info) · **combine**: heatmap (unexpected cold spot) → session recording (why: slow load? confusing label? competing anchor?) · A/B + eye tracking = which variant wins *and* the attention mechanism.
4. **Design implications:** put the load-bearing info where attention lands (top/left of content area) · formatting reduces F-cost: front-load key phrases, headings for layer-cake scanners, break walls of text · watch for **attention sinks** (hero images that eat focus, visual breaks that signal "end of content", competing anchors at one hierarchy level) · validate that the attention *flow* reaches the conversion point — a dead-ending scanpath is a layout bug.

### Behavioral analytics (funnels, cohorts — and the denominators that lie)

Analytics **chooses what to test**; experiments give the causal answer; analytics then tracks whether the effect lasts. Standing alone it cannot say a change *caused* an improvement — users who behave one way differ from those who don't.

1. **Funnels:** define before querying — **conversion window** (onboarding 7 d, upgrade 30 d, activation first session/24 h) · **strict vs relaxed order** (strict for checkout/onboarding linear flows; relaxed for exploratory — real journeys are A→C→B→A→D, not your mental model) · **counting unit** (users vs sessions vs attempts — 3 checkout tries = 1 user/3 sessions/3 attempts) · **report both denominators**: step-to-step conversion (where it leaks) *and* cumulative end-to-end ("80% of step-3 users" ≠ "20% of starters") — pick the one that maps to the decision · find the **biggest step leak first** (30%→40% beats 90%→93%) · always segment (device/channel/new-vs-returning — a falling aggregate is often mix shift) · **a sudden drop is instrumentation until proven otherwise**: event logging changes, version rollout, ETL delay, consent changes — validate raw logs & release dates before proposing product fixes · diagnose with time-between-steps distributions, error events at the drop, 10–15 session recordings of drop-offs.
2. **Cohorts & retention:** cohort = shared entry condition **+ timestamp** — state inclusion rules, TZ, dedup, bots, identity basis (user/device/account/session) · **choose the activity event for value, not vanity** (notification-driven opens inflate retention without satisfaction) · day-n vs **rolling** retention (rolling higher, suits infrequent behavior; exact-day suits daily habits) · **read row-wise** (how one cohort ages) **and column-wise** (do newer cohorts retain better — the monthly leader chart: share of first-time buyers who reordered within 90 d, by first-order month) · smile curve = flattens (PMF) · frown = keeps falling (value/freshness problem) · **locate the cliff**: week1→2 loss = activation problem; week8→12 = long-term value problem — *different fixes* · benchmarks: B2B SaaS wk4 50–70% (wk24 35–50) · consumer sub wk4 30–50 · free apps d30 15–25 · behavioral cohorts (onboarded-in-24 h retains ~3×) → candidate aha-moments.
3. **The traps:** **right-censoring** (yesterday's user has no d30 — exclude immature cohorts or survival analysis/Kaplan-Meier) · **compare same-maturity points** (month-2 vs month-2, never month-1 vs month-6) · small cohorts lie (n=20 with 15 power users) · retention from **signups** dilutes vs from **activated users** — define the activated event, count forward · don't change cohort definitions mid-stream (12-month minimum per definition) · aggregate DAU up while each cohort worsens = acquisition-driven, not product-driven · segment but control false discoveries (pre-registered cuts, Bonferroni/Holm/FDR across 50 slices) · retention vs conversion trade-offs (aggressive prompts lift completion, hurt D30) — pair leading indicators (friend-adds) with guardrails (uninstalls, opt-outs, hides, reports) · always carry **±SE** on conversion (p̂ ± √(p̂(1−p̂)/n)), not point estimates.
4. **Operating loop:** monthly leader chart + weekly cohort review (Amplitude: teams reviewing cohort charts weekly 2.8× more likely YoY growth) → hypotheses → experiment → effect persistence tracked in cohorts.

### Heuristic evaluation (expert inspection: 3–5 evaluators, severity 0–4)

A systematic inspection — evaluators judge the interface against usability principles (Nielsen's 10, published 1994, texts revised 2024; **not** WCAG criteria and **not** specific usability *guidelines*). Cheap, fast, catches what violates obvious principles — but **not** what confuses *your* specific users.

1. **The protocol:** scope = **one task/section/user group/device per session** with a short scenario (domain novices need the scenario) · brief evaluators on population, primary tasks, context · **independent passes only** — 1–2 h each, two walks (learn the flow, then inspect element-by-element), **no note-sharing until done** (group evaluation = the loudest voice anchors everyone; you lose the independence that multiple evaluators buy) · document each finding: heuristic violated × location × likely impact (screenshots) · **merge with affinity diagram, keep solo finds** (evaluators who find few problems still catch some of the hardest) · **rate severity *after* the sessions** — evaluators hunting for problems judge severity poorly, and each only saw part of the list · send the merged list (descriptions deep enough to judge cold) as a questionnaire; **each rates independently, ~30 min** · debrief: agree fixes, record *what works* (the method otherwise ignores positives), pick problems to user-test.
2. **Why 3–5 evaluators:** single evaluators find **20–51%** of problems (you can't tell *which* two-thirds you missed) · groups of 3–5 specialists find **74–87%** (~85% at 5) · each added evaluator finds fewer new ones (diminishing returns → 3–5 is the cost-effective band) · **single-evaluator severity ratings are too unreliable** — mean of three raters is satisfactory for practical purposes.
3. **Severity scale (0–4), from frequency × impact × persistence (+ market impact):** **0** not a usability problem (genuine disagreement — keep it, don't force consensus) · **1** cosmetic — fix only with spare time · **2** minor — low priority · **3** major — high priority · **4** catastrophe — **must fix before release** · frequency = how many users hit it · impact = how hard to overcome (blocked? lost data?) · persistence = one-time learning curve vs recurring obstacle · ordinal, not arithmetic: frequent+high-impact+persistent → 4; strong on one factor only (high impact, rare) → 2–3 · expectation-setting: minor items dominate (case studies: 59 major vs 152 minor) → 4s and 3s first, 1–2s to backlog.
4. **Limits to state honestly:** evaluators are not users (they *guess* at confusion) · domain problems slip past non-experts · needs stay hidden (screens show problems, not wants) · heuristic violations can be deliberate trade-offs — test with users before keeping · **accessibility sits outside** (run WCAG checks separately) · supplement with domain-specific sets (cognitive engineering, medical-device safety) · output = prioritized defect list for user testing, not a substitute for it.

### A/B testing (when it's the right tool, and when it isn't)

**Analytics tells you *what*; experiments tell you *why*.** Behavioral data chooses what to test and supplies the metrics — only a randomized experiment gives the causal answer, then analytics tracks whether the effect lasts. Running A/B on everything is not rigor; it's a way to ship nothing for a quarter.

1. **Use an experiment when:** you need a **causal** claim about a change you control · the change is **reversible and parallel-runnable** · you have a **pre-registered primary metric** + guardrails · traffic is large enough for the effect you care about (small effects × small n = noise you'll act on anyway) · **don't** run one when: the change is one-way (pricing, rebrands — hard to unwind), sample is tiny (ship it, measure before/after with humility), the decision is already made (test theater), or you'd need 6 months for significance (change the design, not the p-value).
2. **Design hygiene:** define the hypothesis *before* looking ("moving X will lift Y because Z") · **randomize at the right unit** — user-level for account experiences, session-level can leak (same user in both arms) · guardrail metrics chosen up front (latency, opt-outs, revenue-per-user) so a winning primary can't hide a bleeding guardrail · **run full weeks** (day-of-week mix distorts) and to a pre-set horizon, not until p<0.05 · peeking = false positives (sequential tests or fixed horizon — decide which) · **SRM check** (sample ratio mismatch = broken randomization, discard) · CUPED for variance reduction on pre-period covariates (same traffic, tighter intervals) · segment cuts pre-registered or corrected — 50 slices × 5% = ~2 false "wins" per test.
3. **Readout discipline:** report **effect size + CI**, not just significance ("+1.2% [−0.3, +2.7]" = no decision, whatever p says) · **absence of evidence ≠ evidence of absence** — an underpowered null is not a "no effect" conclusion · check the **pre-period trend parallel** (difference-in-differences sanity) · novelty/primacy effects: hold long enough to see the second week · **heterogeneous effects**: a flat average can hide "+8% for new users, −6% for power users" — decide whether *that* product decision changes · document what you'll do for each outcome *before* launch (ship / iterate / kill) — prevents post-hoc storytelling.
4. **When n can't come:** quasi-experimental designs (diff-in-diff, synthetic control) for one-off changes · **benchmarking + heuristic evaluation + usability tests** answer most UX questions at n=5–40 without waiting for traffic · the honest stack: **usability test to find problems → experiment to validate the fix at scale → analytics to watch decay.**

### HEART + GSM (Google's UX metrics at scale)

**HEART** (Rodden/Hutchinson/Fu, CHI 2010): five categories of experience quality — **Happiness** (attitudes: CSAT, SUS, ease, perceived speed) · **Engagement** (depth among active users: sessions/user, time, actions) · **Adoption** (new users/feature in a window: signups, activation, feature trials) · **Retention** (return curves: D1/D7/D30, churn) · **Task Success** (completion %, SEQ, errors, time-on-task). Paired with **GSM**: **Goals** (one sentence of *user* success — not "increase revenue") → **Signals** (observable behaviors/attitudes that would show it working) → **Metrics** (the precise number: numerator, denominator, window, population).

1. **Process:** **write the scope first** (whole product vs feature vs microinteraction — HEART is a *feature-level* tool; too granular for one microinteraction, too broad for a product family) → pick **2–3 categories** (all five = 20+ numbers, nothing clearly "the one to move"; high-performing teams rarely track all five) → goal sentence per category → signals with named **data sources** (is it logged today?) → 1–2 metrics each with a **numeric target** → instrument + **baseline before the next change ships** (without a baseline, later numbers aren't evidence) → review at decision cadence (weekly launch / monthly steady / quarterly strategic) → **triangulate** with usability/field research before acting (HEART says *what* moved, research says *why*).
2. **Category selection by job:** new feature launch → **Adoption + Task Success** · deepening an existing flow → **Engagement + Retention** · redesigning a confusing interface → **Happiness + Task Success** · fighting churn → **Retention + Happiness** · internal tool → Task Success + Engagement · **re-run GSM when the goal changes** (launch flow becomes a deepen flow six months later — same feature, different letters).
3. **Signal quality rules from the paper:** signals must be **sensitive to the UX and specific to the goal** — move only when the experience changes, not for unrelated reasons · **failure signals often clearer than success** (abandons, undos) · raw counts rise with traffic and say nothing about experience → **ratios/percentages/averages per user** (report Engagement per-user) · define metrics so two analysts compute the same number; filter bot traffic · keep the list short, secondary metrics on another view.
4. **Common failure modes:** **skipping Goals** (teams start from available data → measure what's easy, not what matters) · **"Task Success = clicked the button"** (the underlying job must complete — pair behavioral completion with SEQ + open probe) · **NPS as feature-level Happiness** (it's brand loyalty — use post-task SEQ/1–7 instead) · **no baseline, no target** (vanity number — always show current vs prior vs target) · **HEART vs AARRR**: different jobs — pirate metrics map the business funnel, HEART measures *quality inside* a stage (AARRR says people drop at checkout; HEART says whether it's Task-Success or Happiness) · PULSE (page views, uptime, latency, 7-day actives, earnings) = business metrics, "low-level or indirect" for judging interface changes · Engagement high + Happiness low = sticky but annoying; Happiness high + Engagement low = used less often by nature (banking app) — read categories *together*, one rise can hide another fall.

## Checklists

- [ ] Tasks written as observable success criteria
- [ ] Recruitment matches the job, not just personas
- [ ] Severity scored by ≥2 reviewers independently
- [ ] Behavioral + attitudinal data both present
- [ ] Metric definitions frozen before the test/experiment
- [ ] AI outputs linked to timestamped source quotes; PII blurred
- [ ] No AI-moderated observation-critical sessions
- [ ] Disconfirming evidence reported
- [ ] Findings land in a searchable repository with owners and next actions

## Metrics

| Method | Benchmark / rule |
|---|---|
| Task success | 78% mid-2025; <50% = redesign |
| SUS | 68 average |
| Time-on-task | 5.5 s median familiar flows |
| Users per round | 5 → ~85% of problems |
| Peak-end (recall) | r ≈ 0.581 |
| Endowed progress | 34% vs 19% |
| Von Restorff lift | 15–40% |
| Settings adoption | d = 0.68 |
| Researcher AI adoption | 80% (+24 pts YoY) |
| Experiment readout | dot-and-whisker, ≥48 h, pre-registered |
| SLA | ≥95% within promise (p95) |

## Anti-patterns

- "How would you use this?" instead of doing-the-task.
- Changing the test script mid-round to chase a hunch.
- Reporting only positive quotes; burying severity-4 issues.
- A/B testing a metric you didn't pre-register; peeking and shipping early.
- Confusing NPS with usability; letting AI "observe" behavior it can't see.
- AI themes with no link back to source — untraceable findings die in review.
- Research without a repository — insights evaporate between studies.

## Gotchas

- Field vs lab: your fast dev machine lies; test on mid-tier devices and networks.
- Panel overlap: B2B participants sit on multiple marketplaces — dedupe across studies.
- Free tiers exist at every layer (Maze, Lyssna, Dovetail, Great Question) — prototype the *workflow* before paying.

## Resources

- NN/g research methods & articles: https://www.nngroup.com/articles/
- Baymard Institute (ecommerce UX benchmarks): https://baymard.com/blog
- Amplitude (taxonomy sizing, North Star): https://amplitude.com/blog · PostHog docs: https://posthog.com/docs
- Mixpanel product analytics: https://mixpanel.com/blog/ · Segment spec: https://segment.com/docs/
- HEART framework (Google): https://services.google.com/fh/files/misc/hea_rit_paper.pdf
- SUS (Usability Scale): https://measuringu.com/sus/ · System Usability Scale interpretation
- WCAG 2.2 for research protocols: https://www.w3.org/TR/WCAG22/
- AAPOR response-rate standards: https://aapor.org/standards-and-ethics/ · Pew question-design guidance: https://www.pewresearch.org/journalism/working-with-survey-questions/
- Bain NPS method: https://www.netpromoter.com/know/ · Gartner CES origin: https://www.gartner.com/en/customer-service-support/insights/customer-effort-score
- CUPED paper (Deng et al. 2013): https://exp-platform.com/Documents/2013-ExperimentsClickpaper.pdf · Kohavi's experimentation book: https://experimentationbook.com
- Evan Miller's A/B tools: https://www.evanmiller.org/ab-testing · SRM checker: https://www.evanmiller.org/srm.html
- NN/g card sorting: https://www.nngroup.com/articles/card-sorting/ · tree testing: https://www.nngroup.com/articles/tree-testing/
- Diary study method (HCI): https://www.interaction-design.org/literature/article/diary-studies-quick-mix · NN/g longitudinal methods overview: https://www.nngroup.com/articles/
- NN/g AI research tools review: https://www.nngroup.com/articles/ai-user-research-tools/ · Baymard Institute: https://baymard.com
- NN/g research repositories: https://www.nngroup.com/articles/research-repositories/ · Dovetail: https://dovetail.com
- MeasuringU SUS/UMUX-Lite: https://measuringu.com/umux-lite/ · Sauro, SUS benchmarks: https://measuringu.com/sus/
- NN/g recruiting: https://www.nngroup.com/articles/recruiting-test-participants/ · User Interviews benchmarks: https://www.userinterviews.com
- Amplitude activation benchmarks: https://amplitude.com/blog/activation-rate · Lenny Rachitsky, activation: https://www.lennysnewsletter.com/p/the-ultimate-guide-to-product-activation
- Braun & Clarke, thematic analysis: https://www.braunandclarke.com/topics/thematic-analysis · User Interviews affinity mapping: https://www.userinterviews.com/blog/affinity-mapping-ux-research-data-synthesis
- Pew Research, survey question order: https://www.pewresearch.org · Krosnick & Fabrigar, scale design (1997)
- EDPB Guidelines 1/2026 (research & GDPR): https://www.edpb.europa.eu · ICO research guidance: https://ico.org.uk
- MeasuringU benchmarks: https://measuringu.com/ux-benchmarks/ · SEQ: https://measuringu.com/single-ease-question/
- NN/g F-pattern: https://www.nngroup.com/articles/f-shaped-pattern-reading-web-content/ · NN/g eye tracking: https://www.nngroup.com/articles/eye-tracking-101/
- Amplitude retention: https://amplitude.com/blog/retention-analysis · Mixpanel cohort reports: https://mixpanel.com/blog/cohort-analysis/
- NN/g severity ratings: https://www.nngroup.com/articles/how-to-rate-the-severity-of-usability-problems/ · Nielsen heuristics: https://www.nngroup.com/articles/ten-usability-heuristics/
- Optimizely stats: https://www.optimizely.com/optimization-glossary/statistical-significance/ · CUPED: https://exp-platform.com/
- HEART paper (CHI 2010): https://research.google/pubs/pub36299/ · GSM: https://research.google/pubs/pub36299/

## Deep reference (`docs/liquid-glass-design-guide.md`)

Search: `usability`, `SUS`, `heuristic`, `Gestalt`, `law of proximity`, `peak-end`, `Von Restorff`, `A/B`, `sample size`, `survey`, `SLA`, `CSAT`, `HEART`, `CVR`.
Blocks: Parts 1–140 (heuristics/laws), 141–293 (behavior/psychology/measurement), 294–431 (vertical benchmarks), 432–487 (experiment/ops patterns).
