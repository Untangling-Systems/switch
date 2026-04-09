# Switch Plugin Development

## Plugin Structure

```
switch/
├── AGENTS.md                           # Dev conventions (this file)
├── CLAUDE.md                           # Shim → @AGENTS.md
├── references/
│   └── shared-enforcement-prompts.md   # Cross-skill enforcement rules
├── skills/                             # Workflow skills
│   ├── sw-diagnose/SKILL.md            # Rider/Elephant/Path diagnosis
│   ├── sw-intervene/SKILL.md           # Orchestrates all 3 intervention types
│   ├── sw-direct/SKILL.md              # Rider interventions (standalone/revision)
│   ├── sw-motivate/SKILL.md            # Elephant interventions (standalone/revision)
│   ├── sw-shape/SKILL.md               # Path interventions (standalone/revision)
│   └── sw-compound/SKILL.md            # Save learnings to stores
├── agents/                             # Research agents
│   └── research/
│       ├── diagnosis-researcher.md     # Searches docs/switch/diagnoses/
│       ├── intervention-researcher.md  # Searches docs/switch/interventions/
│       └── pattern-researcher.md       # Searches docs/switch/patterns/
└── docs/                               # Knowledge stores (created in user's project)
    └── switch/
        ├── current-diagnosis.md        # Active change diagnosis
        ├── diagnoses/                  # Archived diagnoses
        ├── interventions/              # Intervention plans with outcomes
        └── patterns/                   # Cross-initiative learnings
```

## Conventions

* Workflow skills live in `skills/{skill-name}/SKILL.md`

* Each skill has YAML frontmatter with `name:`, `description:`, and optionally `argument-hint:`

* Skills use `sw:` prefix (e.g., `/sw:diagnose`)

* Skills that accept arguments include an XML capture tag after frontmatter

* Reference files (templates, prompts) live in `skills/{skill-name}/references/`

* Cross-skill enforcement rules live in `references/shared-enforcement-prompts.md`. Per-skill enforcement files contain only rules unique to that skill.

* Research agents live in `agents/research/`. They are invoked as subagents by skills during preflight checks to search knowledge stores for prior diagnoses, interventions, and cross-initiative patterns. Skills may also perform direct file reads for simpler lookups.

## Architecture Note

The Switch plugin has a **hub-and-spoke** data flow, unlike the flywheel plugin's linear pipeline. One diagnosis fans out to three parallel intervention types. The `/sw:intervene` skill orchestrates all three in sticking-point priority order. Individual intervention skills (`/sw:direct`, `/sw:motivate`, `/sw:shape`) are available for focused revision of a single dimension.

## Knowledge Stores

Three separate stores with different schemas:

* **`docs/switch/current-diagnosis.md`** + **`docs/switch/diagnoses/`** — Change diagnoses. `current-diagnosis.md` is the active diagnosis. `diagnoses/` holds archived versions with date-stamped filenames. The diagnosis identifies where change is stuck (Rider, Elephant, Path) and why.

* **`docs/switch/interventions/`** — Intervention plans tagged by type (rider, elephant, path) with specific tactics, success criteria, and outcome notes.

* **`docs/switch/patterns/`** — Cross-initiative learnings created by `/sw:compound`. Patterns like "resistance that looks like Rider confusion is usually Elephant fear" or "environment tweaks outperform habit-building for this team."

All files use YAML frontmatter for searchability:

```yaml
---
type: change-diagnosis | intervention-rider | intervention-elephant | intervention-path | change-pattern
tags: [rider, elephant, path, bright-spots, critical-moves, ...]
sticking-point: rider | elephant | path     # Diagnosis files only — primary sticking point
confidence: high | medium | low
created: YYYY-MM-DD
source: [session description]
---
```

## Enforcement Model

Firm but non-blocking. Three levels:

1. **Redirect with reasoning** — Explain why this step matters, ask user to complete it
2. **Warn and flag** — Note the skip in the output, proceed with a warning
3. **Let the output speak** — Downstream skills surface gaps from skipped steps

## Design Principles

* **Friction is the product.** The forced Rider/Elephant/Path decomposition is what produces insight. Do not let users collapse it into a single "change plan."

* **Compound over time.** Each change initiative's diagnosis and outcome feeds the next. Skills search knowledge stores at the start of each session.

* **Framework fidelity.** The Switch framework addresses Rider, Elephant, and Path together. Skipping one is the most common change failure mode. The skills enforce the triad.

* **Built for change leaders.** Surface framework reasoning inline so users understand *why* the Rider needs direction, *why* the Elephant needs motivation, and *why* the Path needs shaping.

* **Plain markdown, git-tracked.** No proprietary formats. All outputs are greppable.

## Pipeline Mode

Each skill has a Pipeline Mode section for programmatic invocation. Pipeline Mode is triggered when a skill is invoked by another skill or an automation — the `disable-model-invocation` context indicates the skill should not prompt the user interactively:

- Skip all AskUserQuestion prompts
- Use provided arguments and sensible defaults
- Make reasonable assumptions and flag them in the output
- Write output files without waiting for confirmation

## Versioning

Every change must update:

1. `.claude-plugin/plugin.json` version (and `marketplace.json` version)
2. `AGENTS.md` structure diagram (if changed)
