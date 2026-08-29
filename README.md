# Skills

My library of Claude Code skills — reusable, versioned procedures that turn a
one-line prompt into a full validated workflow.

Each skill lives in its own folder as a `SKILL.md` (following
[Anthropic's skill format](https://github.com/anthropics/skills)) plus
optional `references/`, `scripts/`, and `assets/`. Skills are grouped by
category.

## Index

### 📊 Data Analysis

| Skill | Version | What it does |
|---|---|---|
| [`dialectical-analysis`](data-analysis/dialectical-analysis/) | v2 | Full end-to-end dialectical analysis of any topic: thesis → antithesis → synthesis, researched across multiple points of view against primary sources, every number provenance-audited, self-judged (no human gates), told through story-driven visualizations. Publishes to [dialecticaldata.com](https://dialecticaldata.com) with the `v2` skill tag, or produces a standalone report with `--report-only`. |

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

## Versioning

Skills carry their version in the description and their history in git.
Major revisions that change the method (not just wording) bump the version —
e.g. `dialectical-analysis` v2 replaced v1's human approval gates with
built-in adversarial self-judgment.
