# Skills

My library of Claude Code skills — reusable procedures that turn a one-line
prompt into a full validated workflow.

Each skill lives in its own folder as a `SKILL.md` (following
[Anthropic's skill format](https://github.com/anthropics/skills)) plus
optional `references/`, `scripts/`, and `assets/`. Skills are grouped by
category.

## Index

### 📊 Data Analysis

| Skill | What it does |
|---|---|
| [`dialectical-analysis`](data-analysis/dialectical-analysis/) | Full end-to-end dialectical analysis of any topic: thesis → antithesis → synthesis, researched across multiple points of view against primary sources, every number provenance-audited, self-judged (no human gates), told through an animated, story-driven HTML report. |

### 🎨 Web Design

| Skill | What it does |
|---|---|
| [`web-design`](web-design/web-design/) | Design and build distinctive, production-grade web interfaces — aesthetic direction that reads the brief instead of defaulting to templates, token systems, layout/copy craft rules, choreographed 60fps motion with tiered reduced-motion accessibility, and generative/ASCII/WebGL signature moments. Consolidated from a working library of 14 design-engineering skills. |

## Using a skill

Point Claude Code (or any skill-aware agent) at the skill folder, or copy it
into your agent's skill directory. Each `SKILL.md` frontmatter description
defines when the skill triggers; the body defines the procedure.

```
skills/
└── data-analysis/
    └── dialectical-analysis/
        ├── SKILL.md
        └── references/
            ├── chart-selection.md
            └── site-integration.md
```
