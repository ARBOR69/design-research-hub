# Skills Library

Structured skills distilled from the research corpus (`docs/`). Each directory holds one `SKILL.md` designed to be loaded directly by an AI agent (YAML frontmatter: `name`, `description`) or used as a human playbook.

## Index

| Skill | Audience | One-line scope |
|---|---|---|
| [web-development](web-development/SKILL.md) | Frontend & full-stack engineers | Performance budgets, CSS architecture, API & PWA patterns, accessibility floor |
| [app-development](app-development/SKILL.md) | Mobile / native engineers | Platform conventions, offline-first, push, gestures, store ops |
| [ui-design](ui-design/SKILL.md) | Product & visual designers | Components, layout systems, typography, color, dark mode, content |
| [motion-graphics](motion-graphics/SKILL.md) | Motion & brand designers | Timing/spacing, easing curves, keyframe workflow, reduced-motion parity |
| [ux-research](ux-research/SKILL.md) | Researchers, PMs, designers | Heuristics, behavioral laws, testing protocols, metric definitions |
| [design-engineering](design-engineering/SKILL.md) | Design↔code hybrids | Tokens, prototyping-in-code, component systems, handoff |
| [ai-workflow](ai-workflow/SKILL.md) | AI-assisted builders | Spec-driven development, review loops, agent instructions hygiene |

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
