---
name: ai-workflow
description: "Load when doing AI-assisted development — spec-driven development (Spec Kit, Kiro, EARS), the Agent Skills open standard, agent instruction hygiene, review loops, verification strategy, or authoring/loading skills for AI agents. Use when the task mentions agents, specs, SKILL.md, or AI coding workflow."
license: MIT
metadata:
  version: "3.2"
  corpus: "liquid-glass-design-guide Parts 466-487"
---

# AI Workflow Skill

Distilled from the Liquid Glass corpus (engineering-practice blocks) + 2026 spec-driven-development and Agent Skills research. Deep-reference the map at the end.

## Principles

1. **Spec first, code second (SDD).** Write what/why/acceptance before how. Good spec: **<2,000 words**, one file next to the code, machine-checkable acceptance in **EARS** syntax ("WHEN [condition] THE SYSTEM SHALL [behavior]"; bugfix variant: "SHALL CONTINUE TO [existing behavior]"), updated in the *same PR* as any behavior change. Three levels of commitment (Böckeler): **spec-first** (guides this task) → **spec-anchored** (kept and evolved with the feature) → **spec-as-source** (edit only the spec; code regenerates — Tessl's bet). **Break-even rule: if you expect the agent to need >2 correction cycles, write a spec; if it's right in one shot, prompt and review.** Skip the ceremony for one-line fixes, renames, and throwaway prototypes.
2. **The 2026 tooling, concretely:** GitHub **Spec Kit** (MIT, 132k+ stars, v1.0 Aug 21, 2026) = slash commands for any of ~30 agents: `/speckit.constitution` (project principles, test-first article) → `.specify` (what/why) → `.clarify` (≤5 targeted questions) → `.plan` (design/data-model/contracts) → `.checklist` ("unit tests for your requirements" — reviewer-owned, implementation may not self-approve) → `.tasks` (dependency-ordered: Setup → Foundational → per-story → Polish) → `.analyze` (read-only cross-artifact consistency) → `.implement` (one task at a time) → `.converge` (assess vs artifacts; only write = append missing tasks; repeat until converged). **Kiro** (AWS): specs first-class in the IDE — `.kiro/specs/{requirements,design,tasks}.md` + `steering/{product,structure,tech}.md` (its AGENTS.md split) + autopilot hooks that flag drift from requirements before review; Quick Spec mode skips gates; builds task dependency graphs and runs independent tasks in waves. Store specs **in the repo as Markdown**, versioned with the change, reviewed in the PR — one spec per feature, not per codebase.
3. **Agent instructions are contracts, not vibes.** Short imperatives ("ALWAYS…"/"NEVER…"), scope-limited to the repo, in version control, reviewed like code (codeowner review on `specs/` and instruction files). Steering/constitution carries what you never want to restate: allowed registries, no new dependency without approval, one test per requirement, no secrets in code *or specs*, target ASVS level. Never paste secrets into specs or prompts.
4. **One task at a time.** Small diffs, single intent, no mixed refactor+feature. Tasks each = one reviewable PR; implement test-first; when implementation reveals the spec was wrong, **change the spec first, then the code**.
5. **Verification is the product — a ticked box is an assertion, not proof.** Agents can write trivially-passing tests or tick after a partial change. Define done as **"the linked test passes in CI"** and review tests against acceptance criteria. Every AI change ships with: tests that fail pre-change, type/lint gates, visual regression for UI, and a human reading the *diff*, not the description.
6. **Enforcement over trust:** hooks (pre-commit/pre-push; Kiro-style event hooks) that block banned files, missing tests, secrets, unformatted output — instruction bloat → hooks is the 2026 industry correction (Thoughtworks Radar, Nov 2026). Long sessions drift; machines don't.
7. **Author skills to the Agent Skills open standard** (agentskills.io, opened Dec 18, 2025; ~46 clients incl. Claude, Codex, Cursor, Copilot, Gemini CLI, Kiro):
   - **Folder = name**: `skills/<name>/SKILL.md`, `name` ≤64 chars, lowercase+hyphens, matches folder; `description` ≤1,024 chars — write it **first**, two sentences: what it does, then "Use when…" with the words a user would actually type (agents match on it; "helps with Next.js" never fires).
   - **Progressive disclosure:** ~100 tokens of metadata advertised at startup → full body **only on activation** (keep <5,000 tokens / 500 lines) → `references/` (load on demand: *"read references/api-errors.md if the API returns non-200"*, not "see references/") → `scripts/` for anything deterministic (a script exiting 0/1 beats prose a model must interpret) → `assets/` for templates.
   - **Body shape:** numbered steps with exact commands, one worked example, edge cases, and a **Gotchas** section holding non-obvious corrections the agent would otherwise rediscover the hard way. Validation loop: do → run check → fix → repeat → only then report success.
   - **Test triggering both ways** (should-load and shouldn't-load prompts) before rollout; validate with `skills-ref validate ./my-skill` (exit 0/1, CI-ready).
8. **Context curation beats prompt length:** the right 5 files, not 500. Append a running decision log. Prefer *why* over rigid *how* when the approach should generalize; pick a default instead of presenting equal options.
9. **Idempotency & kill-switches:** retries must be safe (client UUID idempotency keys, 24 h window, 409 on in-flight — same class as the API pattern); feature-flag AI-generated paths; log what the agent changed and why; postmortems within 24–48 h when it breaks.
10. **Security:** never send secrets to models; sanitize outputs; review generated code for injection and dependency risks; keep agent permissions tight while implementing; read imported requirements before acting; review community extensions/skills before install (prefer known publishers, restrict `allowed-tools`, keep credentials out of skill folders).

## Workflows

### Spec-driven feature
1. Agent interviews you → draft requirements with EARS acceptance criteria incl. "must not" cases.
2. **Human approves requirements before any design** — a well-specified wrong feature is still wrong; that review beats any amount of code review.
3. Technical plan with real decisions recorded as ADRs linked to stories.
4. Tasks = one reviewable PR each, dependency-ordered.
5. Implement one task per session, test-first; gates green every time.
6. Converge against the artifacts; if spec drifted, fix spec + code in the same PR.

### Agent session hygiene
Load the right skill → plan → smallest diff → verify (validator, not vibes) → append decisions to the log → stop. Never end mid-change with red gates.

### Reviewing AI output
1. Diff for correctness *and* taste (does it match the system?).
2. Walk acceptance criteria line by line.
3. Run the verification that would catch a subtle break — "tests pass" is not that.
4. Reject scope creep; extra files = extra risk.

### Authoring a new skill
Real completed task → extract steps that worked + your corrections (→ gotchas) + formats (→ templates) → write description first → number the steps → bundle a validator script → test both trigger directions → iterate on execution traces (if the agent reinvents the same logic each run, it belongs in `scripts/`).

### Context engineering (what the model actually sees)

Context is assembled **per node**, never one global prompt. Six layers: (1) system instructions, (2) short raw window of recent turns, (3) compact summary of older turns, (4) structured facts extracted from the conversation, (5) **filtered** retrieval (tenant, permission, freshness, source authority — policy docs beat random Notion pages), (6) **narrow tool catalog** — only tools valid for this step/role, read vs write labeled.

- **Budget policy:** reserve instructions + output schema → tool schemas actually in use → fixed window for recent messages → fill the rest with ranked retrieval → drop lowest-value first. Also cap max model calls, tool calls, wall-clock, and spend per day — when hit, **stop cleanly** and ask a human or return a partial result with an explanation.
- **MCP (spec 2026-07-28 — now stateless):** servers expose **Tools** (named ops: verb-object like `search_contacts`, one narrow responsibility, reads split from writes, behavioral-contract descriptions, **≤8 flat params** with enums/required fields, idempotency keys on writes, structured size-limited results), **Resources** (URI-addressable context), **Prompts** (user-facing workflows, not hidden instructions). Nested config dictionaries cause hallucinated keys — flatten.
- **MCP security:** tool descriptions from untrusted servers are **free-text that lands in your context** (tool-poisoning class) — treat every server as untrusted; OAuth 2.1 with `mcp:tools:read` vs `execute` scopes; human approval for destructive actions (disable auto-approve in production); validate every payload server-side; note tool failures return JSON-RPC *success* with `isError: true` — observability that only watches JSON-RPC errors records failures as successes.
- **Memory:** compaction summarizes but *omits* detail — keep logs/files for anything required later; structured note-writing (agent writes durable facts, re-reads on demand); sub-agents give deep work a clean window and return distilled results while the coordinator holds the plan.
- **Retrieval:** hybrid — deterministic/keyword where structure exists, semantic only where it doesn't; re-rankers enforce the budget by *choosing*, not appending. Ship prompt/retrieval changes behind an **eval gate** like any API change (missing-doc, conflicting-policy, prompt-injection, overlong-history cases).
- **Logging per model call:** run id + node, instruction version, retrieval source IDs, token counts by section, validation failures, approval events — without leaking secrets.

### Agent evals (the loop that replaces prompt-tweaking)

1. **Two suites, different targets:** **capability evals** ("what can it do?") start *low* — a hill to climb; **regression evals** ("does it still do what it did?") sit near **100%** and run in CI on every change — a drop means something broke. Tasks graduate from capability to regression as they saturate; at 100% with no headroom, add harder cases (retire examples that saturate twice running).
2. **Harness ≠ agent:** you're scoring model *and* scaffold together — same model can pass in one harness and fail in another. **Transcript ≠ outcome:** grade what the system looks like *after* (ticket status, tests green), not what the agent claimed. Grade outcomes, not routes — fixed tool-call sequences punish valid unexpected solutions; use partial credit (verified-customer-but-no-refund still beats stalled).
3. **Grader ladder:** deterministic **code first** (unit tests, schema, end-state queries — free and traceable), **calibrated LLM judge** where code can't reach (rubric, one dimension per judge, allow "Unknown" to avoid hallucination), **humans** to calibrate judges and settle disputes. Judge hygiene: label 20–30 traces by hand → require **75–90% agreement**; different model than the agent; watch **position bias** (swap order, flip = tie) and **length bias** (state brevity is positive); re-calibrate on judge-model changes; judge never grades tasks it helped build.
4. **Start small:** 20–50 real tasks harvested from production traces (enough for expensive multi-step agents); balance the set with *should-not-happen* cases (test only "searches when it should" → you get an agent that searches for everything); write a **reference solution** per task to prove solvability + grader correctness; 0% pass@100 usually = broken task, not incapable agent.
5. **Report more than one number:** pass@1 (single-shot) and pass^k (all attempts — the bar for customer-facing agents) per slice, plus cost/latency (p50/p95); hold out **30%** never touched during prompt dev — train-up/held-down = overfitting. Quarantine flaky tasks (variance >1 across 3 reruns).
6. **Close the loop:** every production failure becomes a task; datasets, rubrics, judge prompts, and graders live **in version control** beside code; wire the harness to CI and fail the build when a dimension regresses past baseline. Log traces, sample for review, route back. (Watch the tooling floor moving — e.g., OpenAI's hosted Evals platform retires Nov 30, 2026: keep harnesses programmable.)

### Agent security (OWASP LLM Top 10:2026)

LLM01 **Prompt Injection** stays #1 with wider scope (input now = user turns, retrieved pages, tool output, images, memory). Root cause is architectural: **instructions and data share one token stream** — no parameterized-query equivalent exists. OWASP: "no reliable prevention mechanism exists today" → **bound the blast radius** instead.

1. **Rule of Two (high-risk agent):** any agent holding [untrusted input + sensitive data] or [untrusted input + state-change/external reach] needs **per-action human approval** showing the *exact rendered action* (not a summary — invisible-character smuggling can diverge display from execution). [sensitive + state-change] needs a documented residual-risk assessment.
2. **Least privilege is the load-bearing control:** an agent that can't send email can't be phished into sending it. Minimal tool set per task, **authorization in deterministic code** — never let the model decide if an action is allowed; policy engine re-validates intent+args at execution time; per-operation scopes (MCP `read` vs `execute`); workload identities for unattended agents, user identity inherited for on-behalf-of calls.
3. **Indirect injection is the agentic killer:** every browsed page, document, email, MCP tool response is an attack vector. Sanitize at **every modality boundary** (text/image/audio/structured — OCR then filter); strip invisible chars at ingest *and* render (zero-width U+200B–U+2060, tag blocks U+E0000–E007F, variation selectors); treat retrieved content as untrusted evidence with delimiters from system instructions.
4. **Output layer (LLM10):** model output is **untrusted user input** at every downstream boundary — HTML-encode before render, parameterize before query, sandbox before execute. Strict output schema validated structurally in app code (catches format, not semantics). Secrets/state-changing power live in code, never in prompts (LLM08: design assuming hidden context is discoverable).
5. **Memory writes are privileged (LLM01 persistence):** an injection that lands in memory/RAG poisons every future session — log the causing prompt, classify instruction/role-modifying content, require approval before cross-session persistence.
6. **Defense in depth, honestly:** prompt-hardening and filters *reduce* success but degrade against adaptive attackers — the controls that survive are privilege limits, human gates, audit trails (who acted, which policy, what decision), and red-teaming (Promptfoo-style adversarial suites) run continuously. Read this list alongside OWASP's **Top 10 for Agentic Applications** (Dec 2025) once the model becomes an actor.

### Reviewing agent-authored PRs

Data: of 25,264 agent PRs across 2,361 repos, **79% were reviewed by the same developer who prompted the agent**; only ~1 in 8 involved multiple humans — and most agent PRs get *no* review at all. Agents are excellent at making CI pass, which is exactly why **green means less than it used to**.

1. **Review order changes:** (1) **CI/workflow/test-config/coverage diffs first** — any change that *weakens CI* (skipped tests, `|| true`, lowered thresholds, gated steps) is a merge blocker until justified; (2) test diff second — deleted/loosened assertions, regenerated snapshots, skipped cases = human review regardless of the rest; (3) then implementation — **trace, don't scan**: follow the critical path input→output, check boundaries (zeros, maxes, empty sets, permissions on every branch).
2. **The seven questions:** size/spread (can you state the purpose in one sentence? >5 unrelated files = split it) · **what did it delete?** (highest-risk lines, easiest to skim) · do tests actually *constrain* (mentally break the implementation — would anything notice?) · blast radius (auth, migrations, billing, secrets, third parties arrive with the same tone as copy changes) · did it reimplement an existing helper (retrieval problem — consolidate) · did docs move with behavior (they're *wrong now*, not "later") · is there a plan in the PR body.
3. **Human-approval policy:** prompter prepares, **a different human approves** (GitHub: your approval of your own Copilot-agent PR doesn't count toward required approvals). Risk-based routing: auto-merge on green for mechanical changes (deps, formatting, generated files); mandatory human for public API/MCP, auth, design system, non-additive schema, payments, secrets, test/CI edits. List sensitive paths explicitly so routing is mechanical.
4. **Agentic review loop that converges:** coding agent → review agent posts findings → author fixes → repeat until clean, **with a ledger**: stable finding IDs, grouped by *bug class* (fix every instance at once), resolved-with-reason entries stay quiet next round, pre-existing issues labeled and excluded from exit condition, cap rounds then escalate to a human with the disagreement summary. Recurring reviewer findings get fixed **at the source** (lint, skill, instruction file), not per-PR.
5. **Highest-leverage habits:** agent **self-reviews before opening the PR** (full file context still in window — cheapest moment to catch a convention breach) · keep AGENTS.md small, correct, and audited (an error there is an error in every PR) · mechanical conventions fail a *check*, not a review comment · run new auto-approval policies in **report-only first**, then path-by-path · watch reverts-within-7-days (DORA instability signal) and duplicate-implementation counts.

### Context engineering: the always-on instruction file

`CLAUDE.md` / `AGENTS.md` / `.cursorrules` are the **always-loaded layer** — session-start context every task inherits. The evidence is humbling: ETH Zurich's *Evaluating AGENTS.md* (Feb 2026) found context files **"do not generally improve task success rates, while increasing inference cost by over 20%"** — and a July 2026 ablation (288 runs) found no measurable correctness change either. So write for what the model **cannot infer**, not for comfort.

1. **Keep (the removal test: would deleting this line cause a mistake?):** exact commands incl. single-test run (pnpm not npm) · stack + versions · conventions that differ from defaults (one *example*, not prose) · module boundaries/import direction · **what must never be touched, and why** · expensive/dangerous operations · env quirks · git etiquette. **Cut:** directory trees, dependency lists, architecture overviews, anything readable from code, style guides (link them), self-evident advice, stale model-era rules.
2. **Size discipline:** start **30–50 lines**, add a rule only after the agent makes the same mistake twice · official guidance **<200 lines** (beyond ~150–200 instructions adherence drops with recency bias; "bloated CLAUDE.md causes Claude to ignore your actual instructions") · Codex's shared budget is **32 KiB** across all files (truncates with a warning) · imports (`@AGENTS.md`, depth 4) organize but **don't reduce context** — they load at launch.
3. **Routing:** files are **concatenated root→cwd, never overridden** — contradictions get picked arbitrarily, so nested files are *additions, not exceptions* · glob-scoped rules (`.claude/rules/` `paths:` / `.cursor/rules/*.mdc` `globs:`) load only on match — zero until matched · multi-step workflows → **skills** (description at start, body on demand) · **hard constraints (banned APIs, security policy) never live only in context files** — pair with lint/pre-commit/settings deny, docs admit the agent "may not follow them."
4. **Tool quirks:** Claude Code reads `AGENTS.md` only when no `CLAUDE.md` exists on the path (v2.1.277+) — a gitignored `CLAUDE.local.md` silently switches it off for one teammate; use committed `CLAUDE.md` with `@AGENTS.md` import (symlinks break on Windows/Edit tool) · cache-friendly: stable prefix ordering, dynamic content last (never reorder system prompt) · audit on model change, big refactors, and quarterly — instruction files decay.
5. **Measure:** `/context` to see what actually loaded · KV-cache hit rate ≥70% · error-recurrence rate (repeat mistakes despite context) · goal-drift frequency · per-extra-function rule-compliance decay (~5.6% per function in one 1,650-session study — small rules in small files).

### Multi-agent orchestration: when (not) to split

The 2026 synthesis: **multi-agent wins when subtasks are read-heavy and parallelizable** (research, search, retrieval, audit) and **fails when write-heavy and coupled** (code, anything two agents touch together). Bench-side rule: if each subagent's whole job fits in one paragraph and it never needs to know what the others did → split; if they must negotiate → don't. Anthropic's research system (+90.2% over single-agent on their eval) came at **~15× token cost**; supervisor architectures add **1.5–2× latency, 2–5× tokens**; a 180-config scaling study found coordination turns **negative once a single-agent baseline exceeds ~45% success**.

1. **Pattern selection:** *Sequential pipeline* (fixed order, no negotiation) · *Parallel fan-out/fan-in* (independent workers + one reducer — workers must be genuinely independent or they duplicate work) · *Supervisor/orchestrator-worker* (routes only, never does the work; structured briefs — objective/format/tools/bounds — not the transcript; workers return **compressed summaries**, context grows sub-linearly) · *Handoff/triage* (different prompts+tools+security boundaries per specialist — the OpenAI SDK shape) · *Hierarchical* (uniform policy across dozens of workers; depth = latency + semantic drift). Reach for supervisor **only** when sub-tasks need fundamentally different system prompts, tool surfaces with security boundaries, model tiers, or memory scopes — same model + same tools + text out = single agent, longer prompt.
2. **Failure catalog (OpenReview, 14 modes):** routing/resource contention · inter-agent misalignment (communication breakdowns, conflicting objectives) · verification failures (validation, error propagation). Supervisor misclassification >80% on boundary domains where worker specialties overlap. Token duplication reaches **86% flat / 72% linear** — fix with **artifact references instead of full-text handoffs**; typed handoff contracts (schema validation at boundaries, ~0.7 confidence floor) catch the majority of malformed-payload bugs.
3. **Hard ceilings in code, not prompts:** max iterations 10 · max tool calls 20 · per-task token cap (~50k start) · **3–8 agents sweet spot** — over-decomposition (8–12 where 3–4 suffice) is 2026's most common architectural mistake (same quality, ~3× coordination overhead). Checkpointer = real infra (Postgres/Redis) so runs resume mid-flight.
4. **Cognition's two principles (worth memorizing):** share **full agent traces**, not individual messages; **actions carry implicit decisions** — two subagents given the same request built inconsistent assets because hidden context diverged. Multi-agent pays when subtasks carry no implicit decisions; it collapses when they share hidden context — *which is most coding*. Enterprise default: **MCP + A2A inside, single agent face out**. Start where existing automation breaks (exception path), stabilize the single-agent step, add routing only when intake is heterogeneous enough to justify it.

### LLM cost optimization (every change needs an eval)

Reference ladder (mid-2026 pricing): routing 40–70% · caching 15–40% · compression 10–25% · semantic cache 20–50% · distillation 70–90% on target task — **run a 50–200 request eval set before and after every change; roll back if quality drops.** Output costs 5× input on every major price list; input spans 80–100× within a provider — right-sizing dominates everything else.

1. **Right-size first:** most production traffic (classify, extract, route, format) doesn't need frontier. **Static routing** (fixed class→tier) → measure the gap → **dynamic routing** only where difficulty varies per request (RouteLLM: 95% of GPT-4 quality at >85% cost cut; FrugalGPT cascade — cheap first, score confidence, escalate: up to 98% savings, but scoring + tail latency + threshold tuning). Anti-pattern: "classifier not perfect" routing 90% to premium — tune the threshold aggressively, err cheap with fallback. Routing dimensions: complexity, output risk (irreversible/user-facing = expensive), latency SLA, tenant budget.
2. **Prompt caching is structural, not a flag:** stable prefix (system prompt, tool schemas, few-shots) → variable content **at the end** (a timestamp near the top defeats it; model switch = cold cache). Reads **0.1×**, writes 1.25× (5 min) / 2× (1 h) — a 5-min cache pays back after one read. Watch **cached-input-ratio per system** (<60% on cache-friendly work = red flag; poorly-cached RAG pays 3–8×, agents 5–10×). Version system prompts separately from variable inputs.
3. **Compression & caching tiers:** rolling summarization of old turns · semantic chunking (relevant passages, not whole docs) · tool-output truncation ("20 most relevant of 10,000") · **target task-success within 2% of uncompressed** (compression ratio and success move together on the dashboard) · exact-match + **semantic response cache** (embed query, GPTCache-style; conservative threshold ~0.75–0.85 cosine — false positives are the risk; 68.8% call reduction reported on repetitive workloads) · **Batch APIs: 50% off** both directions, 24 h window (nightly classification, bulk summaries, eval runs) — and they stack with cache discounts.
4. **Distill when narrow + high-volume:** accumulate reviewed (input, output) pairs → fine-tune small model → eval on held-out golden set → route with frontier as OOD fallback. Pays for intent/entity/structured-output/style tasks; doesn't for open-ended reasoning. You now own retraining cadence — justify only if savings cover ops overhead. (OpenAI winding down self-serve fine-tuning as of Sep 2026 — check current options.)
5. **Instrument:** cost-per-call, cached-input-ratio, task-success **per system**; cost-per-outcome budgeting at team level. Compression invalidates prior model-choice measurements — re-run substitution on post-compression traces; compaction/clearing breaks cache prefixes (clear_at_least so each clear is worth the broken cache).

### RAG that survives contact with production (hybrid + rerank + eval)

The stack the 2026 evidence supports in one line: **hybrid BM25 + dense retrieval → RRF fusion → small cross-encoder rerank over 50–100 → top 5–10 chunks to the LLM**, on ~200–512-token chunks (10–20% overlap, structural splits) with contextual prefixes. Numbers (23k queries, 7.3k docs, arXiv Apr 2026): BM25 R@5 0.644 · dense 0.587 · **hybrid RRF 0.695 · +rerank 0.816**.

1. **Why hybrid:** dense misses exact identifiers (SKUs, error codes, citations); BM25 misses vocabulary gaps ("attrition" vs "employee departures") — route by query type (identifier-heavy → weight BM25/skip vector; exploratory → dense; static 50/50 loses 5–15 pts vs routed). **RRF** (`Σ 1/(k+rank)`, **k=60** from the SIGIR 2009 paper, not critical) fuses by *rank* — no score calibration (cosine ∈[−1,1] vs unbounded BM25 can't be added); keep agreement counts (both retrievers = strong prior). Weighted score fusion edges it out **once you have labeled data** to tune α.
2. **Rerank discipline:** cross-encoder reads query+passage *jointly* (nDCG@10 +15–30%) — one forward pass per pair, so **retrieve-wide (100–1000), rerank-narrow (50–100), truncate shallow (5–10)**; the classic bug is reranking *after* truncation (you've already discarded what it could rescue). Budget 150–250 ms self-hosted (bge-reranker-v2-m3 ≈ Cohere quality, ~8 ms/pair CPU). **Cut it if** it flips <5% of top-10 orderings or you're CPU-latency-bound; **fix ingestion first** if the right chunk isn't retrieved at all (no reranker compensates for bad parsing/tables). Relevance threshold on the top score = the system may say "I couldn't find this" instead of answering from weak context. Access control filters **at/before retrieval** — never after generation (retrieved-then-cleaned text already left the building, maybe to a third-party reranker).
3. **When NOT to RAG:** corpus small enough for 128k context (full manual often beats chunked RAG on coherence/multi-hop) · corpus changes faster than ingestion can keep up (hourly data = real search integration, not batch vector store) · <~10k well-curated chunks (dense + modest reranker hits near-ceiling; dual indexes buy little) · overwhelmingly exact-lookup workloads (BM25 + filters wins).
4. **Eval before and after every change** (chunking, embeddings, corpus, analyser, k): build 50–100 labeled query→chunk pairs; track **recall@k + MRR per retrieval stage** (end-to-end answer quality can't separate retriever from generator failures), plus Ragas-style **context precision (<0.6 = retrieval broken), context recall, faithfulness (<0.7 = hallucinating past context), answer relevancy**. Run ablations — one change at a time against the same set. Rerankers evaluated on MS MARCO alone underperform on domain text — **your labels are the only trustworthy test**. Default boring config first (recursive ~200-token chunks); revisit chunking only when evals say something specific.

### Structured outputs & tool calling (shape guaranteed, meaning yours)

Hierarchy: **free-text + parse** (nothing guaranteed) < **JSON mode** (best-effort bias — can still truncate/wrong-type/omit) < **constrained/grammar-guided decoding** (schema compiled to a state machine; tokens that would violate it are *masked* — structurally valid by construction). Hosted: OpenAI `response_format: json_schema, strict: true` (GA; every field required, `additionalProperties: false`, enums enforced — and **function/tool params use the same mechanism**: tool calling *is* constrained decoding at every major provider) · Anthropic structured outputs (beta) / `tool_choice` any|named · Gemini `response_schema` (or `tool_config` mode ANY — can't combine AUTO tools + response_schema). Self-hosted: **XGrammar** (vLLM/SGLang default) for most; Guidance for interleaved grammar+reasoning.

1. **What strict does NOT enforce:** semantic correctness, `minimum/maximum` numeric annotations (advisory to the grammar), refusal suppression. **Valid ≠ correct** — `quantity: -5` parses fine. Put a real validator (Pydantic/Zod) at the trust boundary and parse into typed objects; **encode rules in field descriptions** ("ISO 8601, must be in the future") — descriptions shape *generation*, validators only reject. Schemas: flat/shallow over deep nesting; **mark truly-optional fields optional** (forcing everything required = fabricated values); enums/consts over free text; ≤50 enums/deep recursion/complex anyOf → consider unconstrained + validate + **one retry** (near-zero error rate, less grammar engineering).
2. **Refusal trap:** a constrained decoder can't emit its usual explanation — providers surface a **refusal field outside the schema** you must check explicitly; skip it and a safety refusal arrives as an empty record flowing downstream as "found nothing."
3. **Tool-calling failure catalog:** hallucinated tool name → registry lookup, return error listing real tools (model self-corrects) · missing/extra args → schema validation fails → **return the error as tool-result data, do NOT execute** · under/over-calling → `tool_choice` auto vs required/forced + minimal toolset · parallel calls → validate each, dedupe writes, return *all* results before the next turn. **Idempotency keys** derived from stable intent (hash of tool+canonical args) — the repair loop must reuse the *same* key or retries double-charge. Bound everything: iterations, tokens, wall-clock, same-args repeats (the stuck-agent signature). Return errors as short data the model can reason about; retryable (timeout/rate-limit, capped backoff) vs fatal (auth/validation → back to model).
4. **Eval discipline:** golden set with **per-field** assertions — **100% valid-rate with 60% field accuracy is worse than a parse error** (it looks fine and ships wrong) · measure semantic accuracy, not just schema adherence · benchmark tool-calling on **BFCL** · pre-warm grammar compilation at startup (first-request compile can take seconds–1 min; cached after) · for streaming, tolerant incremental parsers for UI only — **validate and act only on the completed object, never trigger a tool from a partial parse**.

### LLM observability (traces, tokens, cost — before the bill teaches you)

Standard APM misses the three LLM failure modes: **token-cost explosion** ($0.02 prompt → $0.40 as context accumulates — not a per-request metric), **latency tails** (P50 fine, P99 45 s — averages hide the tail users live in), and **quality drift** (a model/prompt/retrieval change degrades answers while error rates stay green).

1. **OpenTelemetry GenAI conventions (`gen_ai.*`)** — model spans (`{operation} {model}`: `gen_ai.provider.name`, `gen_ai.request.model`, `gen_ai.usage.input_tokens`/`output_tokens`, finish reasons, cached/reasoning tokens) · `invoke_agent`/`execute_tool` spans with `gen_ai.agent.name`, `gen_ai.tool.name`+`call.id` · `gen_ai.conversation.id` ties runs together (propagate to nested spans) · MCP spans join the same trace via trace context inside the request. **Status caveat (Dec 2026): all `gen_ai.*` is Development, not Stable** — conventions moved to their own repo (v0.1.0, Nov 2026) with breaking changes pending (token counters per type, agent run metrics): instrument via libraries, expect dashboard updates.
2. **Content policy (get this wrong = compliance incident):** prompts/completions/tool args are **off by default** (PII) — three tiers: record nothing (prod default) → content on spans (dev only) → **content in separate storage, reference in the trace (production recommendation)** · never log API keys or full responses · never log full prompts in production.
3. **Cost attribution:** tokens are the primitive — multiply by provider price × token type, add **feature/tenant/prompt-version attributes** (no `$` in the conventions: compute from tokens or read vendor `gen_ai.usage.cost`) · reasoning models bill hidden thinking tokens (output count ≠ visible length) · aggregate chain cost = sum children under the parent span (an 8-call agent = one interaction cost) · metrics for spend-rate; **alert on $/hour not monthly total** (a looping agent burns a budget in an afternoon) · watch P99 cost per run, prompt-length outliers, **retry amplification** (each retry multiplies that request's cost).
4. **Rollout (4-week pattern):** W1 instrument (OpenLLMetry/OTel collector + self-hosted Langfuse/Phoenix; record exact library versions) → W2 2–3 evaluators (groundedness, PII, failure regexes) in **shadow mode** emitting `gen_ai.evaluation.result` → dashboards: runs+errors, latency **with TTFT**, tokens+$/hour, model/tool calls per run → alerts: error rate, latency SLO, spend rate, step-limit breaches → W3+ sampled evals + weekly review of worst-scoring traces · keep a small **adversarial-traffic sample** (injection looks like ordinary requests until you monitor for it) · treat prompts as code (versioned, reviewed — not a shared doc).

### Prompting for reasoning models (2026: brief, don't hand-hold)

Reasoning models run their own thinking pass (adaptive on current Claude; effort-parameter controlled; OpenAI thinking modes; Gemini thinking). **The 2026 heuristic: write a clear brief and set a thinking budget — don't script the reasoning.**

1. **What to remove:** blanket "think step by step" / "show your work" (redundant on frontier models; on complex tasks outputs are statistically indistinguishable, on simple tasks it adds verbosity — and over-specifying steps can *anchor the model to a worse strategy than it would pick itself*) · persona backstories, "you are an expert", excessive politeness · **few-shot chains with visible "Step 1… Answer:"** (the model treats them as a format constraint and emits a visible chain instead of a conclusion — every example you remove is one fewer constraint on its internal reasoning). **What still works:** the goal + constraints, a worked example showing **input → final answer only** (0–1 examples; chat models: 3–5), and asking for reasoning in a *specific format* or a structured section before the answer when you actually want to see it.
2. **Where few-shot still wins:** novel/proprietary formats (unusual MDX, report layouts) — pattern-match with 2–5 *diverse* high-quality examples covering edge cases, not five variants of the happy path · taxonomies subtle → 2–3 diverse examples + an "unknown/null" option on every field · voice examples ("write like this paragraph" ≫ "professional tone").
3. **Parameters:** **reasoning depth (`reasoning_effort`/thinking budget) is the lever, not temperature** — budget = cost-and-latency dial: max for multi-step analysis/tricky code/planning, light/fast model for extraction, formatting, short factual answers (same quality, fraction of tokens) · temperature for the *answer*: 0.0–0.3 structured/extract, 0.3–0.5 technical writing, 0.7–1.0 creative — **but** reasoning models often ignore or reject temperature/top_p entirely (current Claude flagships reject non-default values; OpenAI thinking ignores it) — prefer the model's structured-output mode over temperature-tuning for anything that must validate · `max_output_tokens` bounds cost, doesn't hint length (thinking + response share the cap — set 16k–64k+ for hard tasks) · reasoning tokens are billed but not returned — never parse hidden reasoning for application logic (unstable across versions).
4. **Model choice heuristic:** reasoning model when multi-step + verifiable answer, multiple interacting constraints, **chat model passes evals 60–80% and failures are reasoning errors not format errors**, latency >5 s OK · stay chat-model for single-step extraction/classification, <2 s latency, cost-bound calls, or **retrieval is the bottleneck, not reasoning** · hybrid: chat for the chain, reasoning for the one step that needs it · CoT/self-consistency sampling (N paths + majority vote) remains valid on *non-reasoning* models only — N× the cost, needs extractable answers.

### TDD with AI agents (you own the spec, the agent owns the implementation)

The failing test defines "done" in a form the agent can't fake — and it can't validate its own bugs if it didn't define what passing means. Division of labor: **Red** = you write the failing test (agent may draft under tight control, review for missed edge cases) · **Green** = agent writes minimal code, you review · **Refactor** = name the quality goal and scope explicitly ("refactor is an underspecified verb — the agent will refactor *something*").

1. **Phase discipline (prompt contracts):** **Red:** "write a failing test for [behavior] in [file], fail because [function] doesn't exist, do NOT implement/stub/modify anything else" — refuse every time: implementing the function, speculative extra tests, mocks for nonexistent code · **Green:** "make this test pass with the smallest change; test file is read-only; no new deps/files; output a diff; run the suite" · **Refactor:** "all tests pass; refactor [scope] for [readability/extraction/rename]; no behavior or public-API change; small verifiable steps" — concrete goals work (extract helper X, early returns in F), "improve the code" doesn't · **commit tests first** regardless of agent (Codex CLI/Gemini CLI run suites inside their own loop — faster feedback, faster cheating).
2. **The failure catalog:** **agent weakens the test to pass it** (test-file changes in a green diff = instant reject; consider read-only test dirs) · **tautological tests** (expected value computed the way the code computes it → passes by construction; literals/worked examples/spec only) · **implementation-coupled tests** (break on internal rename though behavior unchanged; mocked internals + call counts) · **horizontal slicing** (bulk tests before any implementation = verifying *imagined* behavior; vertical slice: one seam, minimal impl, tracer-bullet first cycle) · **shared blind spots** (model forgot timezones in code → forgets them in tests → green suite agrees with itself) · **mock-everything green** (unit test mocking the DB never catches a SQL error — add integration against real services/realistic fakes) · over-abstraction during refactor (refuse new interfaces/extensibility layers unless requested).
3. **Assertion litmus:** "would this pass if the function were completely broken but returned something truthy?" → if yes, it isn't a test.
4. **Process shapes that work:** the **spec markdown** as living test list (updated alongside code; some teams treat spec-as-source + LLM-as-compiler, verified by lint/static/tests/review instead of code reading) · **plan-mode then agent-mode** (spec first, tests reviewed before any code, implement, then refactor) · **phase-specific agent files** (TDD-red/green/refactor prompts with *manual* handoff checkpoints — intentional control points) · auto-test hooks (run suite after every edit; pytest `-x`) · browser/slow tests come **after** behavior works (red-green loop doesn't pay at Playwright speed — state it in CLAUDE.md) · for evals: a committed set of failing tests = objective pass@k measurement of multi-step work.

## Checklists

- [ ] Spec exists, <2,000 words, EARS acceptance, one source of truth
- [ ] Requirements approved by a human *before* design/implementation
- [ ] One intent per diff; one task per PR
- [ ] Tests would fail without the change; "done" = linked test passes in CI
- [ ] Hooks blocked banned patterns pre-push (enforcement, not trust)
- [ ] Secrets absent from prompts, specs, logs, outputs
- [ ] Feature flag + kill-switch on risky paths; retry idempotent
- [ ] Decision log updated; spec updated in same PR as behavior change
- [ ] Human read the diff, not the summary
- [ ] (For skills) frontmatter validates; SKILL.md <500 lines; both trigger directions tested

## Metrics

| Item | Target |
|---|---|
| Spec length | <2,000 words, single file, in-repo |
| SDD break-even | >2 expected correction cycles → spec |
| Skill body | <500 lines / <5,000 tokens; metadata ~100 tokens |
| Diff size | one intent, reviewable in one sitting |
| Gate coverage | tests + types + lint + (visual + a11y for UI) |
| Spec staleness | 0 — updated same PR |
| Hook violations caught pre-push | 100% |
| Time-to-verify | minutes, not hours (else people skip it) |
| Postmortem window | 24–48 h |

## Anti-patterns

- Thousand-word instruction files nobody reads — replaced by enforced hooks.
- "Trust the model" with no test gate; treating a ticked tasks.md as proof.
- Spec written after the code (or never); specs for one-line fixes.
- Wide "while we're here" diffs from agents.
- Pasting the entire repo into context instead of curation.
- Shipping generated code without human diff review.
- Non-idempotent retry loops (double-charging, duplicate writes).
- Skills with vague descriptions ("helps with Next.js") that never fire — or that fire on everything.

## Gotchas

- Spec Kit's `.implement` asks before proceeding on unchecked checklist items — checklist review is *reviewer-owned*.
- Kiro can inflate a small bugfix into 4 stories + 16 criteria; push back and use Quick Spec.
- Long specs get approved unread, like oversized PRs — split the feature.
- Specs go stale after launch unless someone owns them — archive as historical or keep current on purpose.
- Progressive disclosure only works if reference-file triggers are explicit conditional instructions.

## Resources

- Agent Skills open standard (spec + authoring best practices): https://agentskills.io/specification · https://agentskills.io/skill-creation/best-practices
- MCP specification: https://modelcontextprotocol.io · MCP security considerations: https://modelcontextprotocol.io/specification/2025-06-18/basic/security
- GitHub Spec Kit: https://github.com/github/spec-kit · Kiro (AWS, EARS specs): https://kiro.dev
- Context engineering guide (Sourcegraph): https://sourcegraph.com/blog/context-engineering
- Anthropic agent skills docs: https://docs.claude.com/en/docs/claude-code/skills (client-agnostic patterns)
- Thoughtworks Technology Radar (Nov 2026, instruction bloat → hooks): https://www.thoughtworks.com/radar
- Anthropic: Demystifying evals for AI agents: https://www.anthropic.com/engineering/demystifying-evals-for-ai-agents
- SWE-bench Verified (outcome grading): https://www.swebench.com · LangChain eval readiness checklist: https://blog.langchain.dev
- LLM-as-judge calibration practices: https://arxiv.org/abs/2306.05685 (Judging LLM-as-a-Judge MT-Bench)
- OWASP Top 10 for LLM Applications 2026: https://genai.owasp.org/Top-10-for-LLM-Applications/ · prompt injection glossary: https://genai.owasp.org/glossary/prompt-injection/
- OWASP Agentic Applications Top 10: https://genai.owasp.org/top10-agentic-applications/ · Promptfoo red-teaming: https://promptfoo.dev
- GitHub: reviewing Copilot agent PRs: https://docs.github.com/en/copilot/concepts/ai-models/coding-agent · Pragmatic Engineer on code-review change: https://newsletter.pragmaticengineer.com/p/what-is-happening-with-code-reviews
- AGENTS.md spec: https://agents.md · Claude Code memory docs: https://code.claude.com/docs/en/memory · Cursor rules: https://cursor.com/docs/context/rules
- Anthropic multi-agent research system: https://www.anthropic.com/engineering/built-multi-agent-research-system · Why do multi-agent LLM systems fail?: https://arxiv.org/abs/2503.13657 · Cognition, Don't Build Multi-Agents: https://cognition.ai/blog/dont-build-multi-agents
- Anthropic prompt caching: https://docs.anthropic.com/en/docs/build-with-claude/prompt-caching · RouteLLM: https://github.com/lmsys/routerllm · FrugalGPT: https://arxiv.org/abs/2305.05176
- RRF (Cormack et al., SIGIR 2009): https://trec.nist.gov/pubs/trec18/papers/WM.WEB.QUERY.1.pdf · Ragas: https://docs.ragas.io · LangChain RAG eval: https://python.langchain.com/docs/guides/rag-evaluation/
- OpenAI structured outputs: https://platform.openai.com/docs/guides/structured-outputs · BFCL: https://gorilla.cs.berkeley.edu/leaderboard.html
- OTel GenAI conventions repo: https://github.com/open-telemetry/semantic-conventions-genai · OpenLLMetry: https://github.com/traceloop/openllmetry
- Anthropic, extended thinking: https://docs.anthropic.com/en/docs/build-with-claude/extended-thinking · OpenAI reasoning guide: https://platform.openai.com/docs/guides/reasoning
- Martin Fowler, TDD: https://martinfowler.com/articles/practical-test-pyramid.html · Anthropic, effective agents: https://www.anthropic.com/research/building-effective-agents

## Deep reference

- `docs/liquid-glass-design-guide.md` — search: `idempotency`, `feature flag`, `kill-switch`, `postmortem`, `code review`, `testing`, `technical debt`, `observability`.
- Corpus blocks: Parts 466–475 (API/engineering patterns), 476–487 (ops); `REPORT.md` §5 for the skill-to-corpus map.
