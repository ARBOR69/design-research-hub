# Design Research Hub

A deep-research corpus on **interface design, product UX, and software engineering patterns** — plus a library of structured, AI-loadable skills distilled from it.

> **Scale:** 597 research parts · ~3,899 cited sources · ~930 research operations · plus a closed 32-part Dynamic Island report.

## What's inside

| Path | What it is |
|---|---|
| [`REPORT.md`](REPORT.md) | **Start here** — comprehensive report: methodology, coverage map, headline findings, limitations |
| [`docs/liquid-glass-design-guide.md`](docs/liquid-glass-design-guide.md) | The main corpus — 597 parts, from fundamentals (frame budgets, Gestalt, APCA) to verticals (med spa, ski resorts, DMV-adjacent services) with a full source index |
| [`docs/dynamic-island-deep-research.md`](docs/dynamic-island-deep-research.md) | Closed 32-part companion report on Apple's Dynamic Island paradigm |
| [`skills/`](skills/README.md) | **7 structured skills** for AI agents and human playbooks: web dev, app dev, UI design, motion graphics, UX research, design engineering, AI workflow |
| `LICENSE` · `COPYRIGHT` | MIT license + attribution/trademark notice |

## Quick start

**For a human reader**
1. Read [`REPORT.md`](REPORT.md) for the map of everything.
2. Jump into `docs/liquid-glass-design-guide.md` via its table of contents — parts are compressed briefs with a closing "law" sentence each.
3. Use `skills/<role>/SKILL.md` as a day-to-day checklist for your craft.

**For an AI agent**
1. Load the relevant `skills/<name>/SKILL.md` as the operating skill for the task.
2. When a skill says "see corpus," deep-reference `docs/` (search by keyword — the files are plain Markdown).
3. For cross-cutting questions, read the relevant block in `REPORT.md` §3 (Coverage Map) first, then drill in.

## Skills

```
skills/
├── web-development/    performance, CSS architecture, APIs, PWAs
├── app-development/    mobile conventions, offline, push, gestures
├── ui-design/          components, layout, type, color, dark mode
├── motion-graphics/    timing, easing, keyframes, reduced-motion
├── ux-research/        heuristics, behavioral laws, testing, metrics
├── design-engineering/ tokens, prototyping-in-code, system contribution
└── ai-workflow/        spec-driven development, review loops, skill authoring
```

Each skill is a single `SKILL.md` with YAML frontmatter (`name`, `description`) so it can be dropped into an agent's skill loader as-is.

## Provenance & quality

- Every claim in `docs/` traces to a citation in that file's Source Index.
- Known-bad sources are excluded (see `REPORT.md` §2.2).
- Unverified single-source claims are labeled as such.
- Numbers are date-stamped; treat vendor pricing as a 2024–2026 snapshot.

## License

MIT — see [`LICENSE`](LICENSE) and [`COPYRIGHT`](COPYRIGHT). Inline source citations in `docs/` must be retained when excerpts are redistributed.

---

*Compiled 2026-12-03 · Mangaluru, IN*
