# Crab Graph

Codex skill for designing and executing raw-resource → evidence/source → domain ontology graph SSOT workflows for crab runtimes such as little-crab and DuckCrab.

## What this skill is for

- Build product-facing domain ontology graphs from raw sources.
- Preserve explicit evidence/source grounding for every materialized graph fact.
- Use the OpenCrab 9-space grammar as a compatibility lens, not as a generic storage schema.
- Design PlantOntology-grade packs with representative domain queries, validation checks, and source/evidence handoff.

## Contents

- `SKILL.md` — main skill instructions.
- `agents/openai.yaml` — skill interface metadata.
- `evals/evals.json` — lightweight evaluation prompts and expectations.

## Install

Clone this repository into your Codex skills directory:

```bash
git clone https://github.com/tteggu87/crab-graph.git ~/.codex/skills/crab-graph
```

Then start a new Codex session so the skill loader can discover it.

## Usage

Invoke the skill when you want raw resources turned into a source-backed domain graph, for example:

```text
Use crab graph for PlantOntology. Raw sources are species JSON, nursery farms, climate indicators, and regulations. Design the little-crab workflow.
```

