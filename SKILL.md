---
name: crab-graph
description: Build a domain-specific evidence-rich ontology graph SSOT from raw sources using crab runtime MCP. Use when the user wants raw data turned into source-backed domain graphs for Cypher, MCP tools, API, recommendation, GraphRAG, or relationship analysis; when discussing PlantOntology/OpenCrab-style workflows; or when they ask for crab/little-crab/DuckCrab graph pack design where the domain graph is the product-facing truth and evidence chunks remain inspectable.
metadata:
  short-description: Raw sources to domain graph SSOT
---

# Crab Graph

Use this skill to design or execute a **raw resource → evidence/source → domain ontology graph SSOT** workflow for crab runtimes such as little-crab or DuckCrab.

This skill is intentionally **domain-graph-first but evidence-rich**. Do not offer canonical/hybrid alternatives inside this workflow. If the user wanted a canonical MetaOntology graph instead, this is the wrong skill.

## Core contract

The workflow has exactly three conceptual layers:

```text
raw resource layer
→ evidence/source layer
→ domain ontology graph SSOT
```

The domain graph is the authoritative graph for:

- Cypher queries
- little-crab MCP tools
- APIs
- recommendation engines
- relationship analysis
- domain expert review

The evidence/source layer is authoritative for:

- full extracted text or source chunk bodies
- content hashes
- resource/source/chunk identity
- citations and answer grounding
- vector/lexical indexing inputs

## PlantOntology-grade target

When the user asks for a serious or gold-standard ontology pack, use
PlantOntology as the design target:

```text
domain product graph first
representative domain queries first
explicit source/evidence grounding
OpenCrab 9-space core preserved
domain labels and relations stay product-facing
```

Do not start by flattening raw fields into generic OpenCrab categories. Start by
asking what the product/domain graph should make easy:

- What should a domain expert query?
- What recommendations or decisions should the graph power?
- Which labels are first-class domain objects?
- Which relations are first-class domain relationships?
- Which filters or controls behave like levers?
- Which outcomes/KPIs prove the graph is useful?

A PlantOntology-grade pack must include:

1. domain-native node labels;
2. domain-native relationship names;
3. at least five representative domain queries written before ingest;
4. evidence/source linkage for every materialized domain fact;
5. explicit 9-space core fields for compatibility;
6. a clear distinction between observed attributes, claims, outcomes, levers,
   and policies;
7. acceptance tests or validation queries that prove the graph answers real
   product questions.

Rough OpenCrab packs may start with `resource -> evidence -> concept`, but a
PlantOntology-grade pack must not stop there when the domain itself contains
meaningful first-class labels, relations, levers, outcomes, or policies.

### Default design-contract mode

Do not make the user write a long prompt to get good pack design. When the user
asks for a serious pack, PlantOntology-grade pack, OpenCrab-style pack, 9-space
pack, dogfood pack, or says the graph should be "정석", apply this mode by
default.

In design-contract mode, do **not** use heuristic semantic guessing as the
source of truth. The pack author must explicitly declare the design contract,
and the runtime/agent should only check structural consistency against that
contract.

```text
No: field name looks like tolerance, so it is a lever.
No: long string looks like source text, so warn heuristically.
No: label name looks like Species, so force concept/Entity storage.

Yes: author declares SelectionLever requires affected_outcome_refs.
Yes: author declares source text owner is source_documents/evidence ledger.
Yes: author declares Species keeps domain label with concept role metadata.
```

If a contract is missing, produce a compact contract draft before schema design.
The user should be able to trigger the full behavior with a short instruction
such as:

```text
crab graph로 PlantOntology-grade 계약 모드로 설계해줘.
```

The compact contract draft must cover only:

1. nine-space answers;
2. representative domain queries;
3. domain labels and role metadata;
4. domain relations and 9-space compatibility metadata;
5. source/evidence ownership;
6. lever/outcome declarations;
7. policy declarations;
8. materialize/defer decisions.

Keep the contract concise. Do not expand it into a broad workflow engine.

Do not treat the domain graph as graph-only storage. Content-heavy packs are incomplete unless graph nodes/edges can be traced back to source/evidence chunks.

Examples of valid domain graph SSOT shapes:

```cypher
(:Species)-[:COMPANION_OF]->(:Species)
(:Species)-[:SUITABLE_FOR]->(:ClimateZone)
(:FantasyCharacter)-[:MEMBER_OF]->(:Guild)
(:Restaurant)-[:RECEIVED_AWARD]->(:Award)
```

Do **not** automatically collapse these into:

```text
concept/Entity --related_to--> concept/Entity
```

## Required little-crab MCP usage

Use crab runtime MCP as the execution and verification surface. MCP usage must be explicit in the plan or report. Tool names may be exposed by little-crab or DuckCrab depending on the runtime; prefer the domain/source-aware tools when available.

Required checkpoints:

1. **Grammar orientation**
   - Use `ontology_manifest`.
   - Read the 9-space MetaOntology grammar before schema design.

2. **Existing graph check**
   - Use `ontology_graph_schema` when available.
   - Identify existing labels, relations, domain packs, indexes, or conflicts.

3. **Ingest**
   - For structural domain graph nodes, prefer `ontology_domain_bulk_add_nodes`.
   - For structural domain graph edges, prefer `ontology_domain_bulk_add_edges`.
   - For content-bearing nodes/evidence chunks, use `ontology_pack_content_ingest`.
   - If domain/source-aware bulk tools are unavailable, use the closest validated write tools and record the limitation.
   - If no write tool is available, stop before ingest and produce a non-ingested manifest plus blocker report.

4. **Query verification**
   - Use `ontology_cypher_readonly` or the available read-only graph query surface.
   - Verify at least five representative domain-native queries.
   - Use `ontology_retrieve_detail` to verify graph/vector/lexical evidence balance when retrieval tools are available.
   - Use `ontology_content_detail` and `ontology_evidence_lookup` when available to verify source/evidence handoff.

5. **Evidence capture**
   - Report tool names, query text, row counts, and rejected schema assumptions.
   - Report source/evidence row counts, chunk linkage counts, and sample evidence lookup results.

## How to use the 9-space grammar

The 9-space grammar is a **semantic design lens**, not the domain graph storage schema.

Before assigning domain labels to 9-space roles, run the **9-space question
gate**. This gate is mandatory and must appear before schema design in the plan
or report.

```text
1. subject   — 누가 행위자/권한 주체/판단 주체인가?
2. resource  — 어떤 문서·파일·데이터셋·도구·프로젝트를 다루는가?
3. evidence  — 실제 원문·관측·로그·row·chunk 근거는 무엇인가?
4. concept   — 근거에서 드러나는 핵심 엔티티·개념·주제·분류는 무엇인가?
5. claim     — 근거로부터 어떤 주장·해석·가설·판단 후보가 생기는가?
6. community — 어떤 군집·세그먼트·cohort·topic cluster로 묶이는가?
7. outcome   — 어떤 결과·위험·KPI·성과·예측 대상과 연결되는가?
8. lever     — 무엇을 조정하거나 개입하면 outcome이 달라지는가?
9. policy    — 어떤 접근권한·민감도·승인·분류·거버넌스 규칙을 따라야 하는가?
```

Use the answers to these questions to decide the domain schema. Do not start by
classifying extracted fields into spaces. First ask the questions, then map the
answers to domain labels, relations, and semantic metadata.

OpenCrab compatibility still requires an explicit **9-space core** for every
materialized node/edge. The question frame does not replace `space`,
`node_type`, and valid 9-space relations; it explains why they were chosen.

For each materialized node, record:

```yaml
nine_space_core:
  space: subject|resource|evidence|concept|claim|community|outcome|lever|policy
  node_type: <valid node type from ontology_manifest>
semantic_design:
  primary_semantic_role: <same or more precise role>
  secondary_semantic_roles: []
domain_overlay:
  domain_label: <domain-native label, when applicable>
```

For each materialized edge, record:

```yaml
nine_space_core:
  from_space: <space>
  relation: <valid relation from ontology_manifest>
  to_space: <space>
domain_overlay:
  domain_relation: <domain-native relation, when applicable>
```

Rough OpenCrab packs may still be valuable if this 9-space core is intact:
`resource -> evidence -> concept` with valid `contains`, `mentions`,
`exemplifies`, or `subclass_of` edges preserves a queryable skeleton even when
claim/community/outcome/lever/policy are not yet modeled. Do not erase this
minimal skeleton in pursuit of a richer domain graph.

Prefer `semantic_space_hint`, `primary_semantic_role`, and
`secondary_semantic_roles` in design artifacts. Avoid `canonical_space` as a
design term unless the target runtime explicitly requires that storage adapter
field; it is too strong for most domain graph planning because the domain graph
remains the product-facing truth.

If the user request lacks enough information to answer `subject`, `resource`,
`evidence`, or `policy`, ask one short clarifying question before schema design
unless the missing information can be safely inferred from provided files.

Lever gate:

- A lever is a declared **control surface**. It may be a product/query selector,
  an analysis threshold, an operational control, an experimental ablation, or a
  real-world intervention.
- Do not make the observed attribute itself the lever. Keep the observed domain
  node/attribute in its native role, then add a separate selector/threshold
  lever over it when the product or analysis workflow can control that surface.
- Product/query selector levers are valid when they change candidate sets,
  cohorts, recommendation sets, triage queues, or measurable dashboard KPIs.
  They do not need to be real-world causal interventions.
- Causal/intervention levers are stricter: they require a plausible actor,
  intervention surface, and outcome effect. If raw evidence does not contain the
  intervention, keep it as a deferred lever candidate.
- A lever must point to measurable outcomes or measurable selection effects
  through explicit `raises`/`lowers`/`stabilizes`/`optimizes` edges.
- Valid patterns:
  - `AgeGroup` stays a concept/community; `age_group_selector` is a lever.
  - `ClimateZone` stays a concept/context; `climate_zone_constraint` is a lever.
  - `readmission_risk` stays an outcome/score; `readmission_risk_threshold` is a lever.
  - `PromptSlot` stays a concept; `remove_prompt_slot` is an ablation lever.
- Invalid pattern:
  - Reclassifying every observed attribute node itself as a lever.
- If no selector, threshold, workflow control, ablation, operational control, or
  intervention can be declared, say `no valid control surface yet` and defer
  lever nodes.

Always call `ontology_manifest`, then annotate candidate domain nodes and relations with semantic roles:

- `subject`
- `resource`
- `evidence`
- `concept`
- `claim`
- `community`
- `outcome`
- `lever`
- `policy`

Use these annotations to check whether the domain model is conceptually coherent.

In domain graph SSOT mode:

- Domain labels remain domain labels.
- Domain relations remain domain relations.
- 9-space roles may be stored as `semantic_space_hint`, `primary_semantic_role`,
  `secondary_semantic_roles`, hidden compatibility metadata, or design notes.
- Internal little-crab storage compatibility fields are implementation details, not the user-facing schema.

## Non-negotiable rules

- Do not offer `canonical_graph_ssot` or `hybrid` as options.
- Do not treat the domain graph as a derived projection.
- Do not lower domain labels to canonical labels unless the user explicitly leaves this skill.
- Do not lower domain relations to `related_to` unless that is the actual domain relation.
- Do not create domain edges that cannot be explained back to raw evidence or an explicit human-authored rule.
- Do not store full raw text, notebook cell bodies, slide text, transcripts, or long document chunks directly on graph node properties.
- Treat content-bearing nodes as incomplete unless they have deterministic `source_id`, `chunk_id`, and `content_hash` linkage to `source_documents`.
- Do not call a content-heavy pack "retrieval ready" merely because graph nodes exist.
- Do not rely on graph-only retrieval for natural-language questions; validate graph, vector, lexical, and source-detail paths when available.

## Workflow

### 1. Raw source access checkpoint

Document how raw sources were discovered and read:

- file paths, URLs, connector paths, or uploaded files
- tools used to inspect them
- raw formats: JSON, CSV, PDF, Excel, Markdown, database, web export
- known source boundaries and missing files

Assign stable `resource_id` values for non-trivial files, folders, URLs, datasets, or imported ontology packs. Raw binaries may remain outside the database, but their path/URI/hash must be recorded when available.

### 2. Raw inventory

For each source, identify:

- record type
- stable identifier field
- candidate domain nodes
- candidate domain relations
- candidate properties
- ignored or deferred fields
- provenance fields

Also identify evidence chunk candidates:

- text chunks
- table/column profiles
- distributions
- image captions / OCR text / CLIP descriptors
- slide/page/notebook cells
- summaries
- extracted claims
- human-authored rules

### 3. MCP grammar orientation

Use `ontology_manifest`.

Annotate candidates with 9-space semantic roles. Example:

```yaml
Species:
  semantic_space_hint: concept
ClimateZone:
  semantic_space_hint: outcome
Regulation:
  semantic_space_hint: policy
NurseryFarm:
  semantic_space_hint: subject
```

The annotation helps reasoning; it does not replace the domain label.

### 4. Domain graph schema

Create a domain pack schema:

```yaml
pack_id: plantontology_v1
ssot: domain_ontology_graph

nodes:
  Species:
    key: id
    required:
      - id
      - scientific_name
      - korean_name
    semantic_space_hint: concept

relations:
  COMPANION_OF:
    from: Species
    to: Species
    required:
      - strength
    semantic_space_hint: concept_to_concept
```

Schema must include:

- node labels
- relation types
- allowed from/to labels
- identity rules
- required properties
- provenance requirements
- index/search fields

### 5. Representative Cypher first

Write at least five domain-native queries before finalizing schema.

Good queries should look like the domain:

```cypher
MATCH (s:Species)-[r:SUITABLE_FOR]->(c:ClimateZone {code: "KR-6a"})
RETURN s, r
ORDER BY r.score DESC
```

If the query needs awkward property filtering for normal domain usage, the schema is probably wrong.

### 6. Raw-to-graph mapping rules

Define deterministic extraction rules:

```yaml
rules:
  - id: species_records_to_species
    source: data/species/*.json
    creates: Species
    key: id

  - id: species_climate_zones_to_suitable_for
    source_field: climate_zones[]
    creates: SUITABLE_FOR
    from: Species.id
    to: ClimateZone.code
```

Every mapping rule must say whether a raw field becomes:

- node
- edge
- property
- provenance
- ignored
- deferred

### 7. Provenance

Every domain node and edge must remain explainable from the raw layer.

Required provenance fields:

- `pack_id`
- `resource_id` when available
- `source_file`
- `source_record_id`
- `extraction_rule`
- `data_quality_tier`

For edges, also require one of:

- `source_field`
- `rule_id`

Optional provenance fields:

- `confidence`
- `review_state`
- `curated_by`
- `generated_at`
- `source_url`

## Evidence index contract

For content-heavy packs, define an evidence index before ingest. Minimum recommended source metadata:

```yaml
resource_id: <stable raw/file/url/dataset id>
source_id: <stable pack-scoped source id>
chunk_id: <stable chunk id>
content_hash: <sha256 of persisted source text>
modality: text|code|notebook_cell|slide|dataset_column|image|audio|video|binary_metadata
evidence_kind: text_chunk|summary|distribution|table_profile|column_profile|image_caption|ocr|claim|rule
node_refs:
  - node_id: <domain node id>
    domain_label: <domain label>
edge_refs:
  - from_id: <source node id>
    relation: <domain relation>
    to_id: <target node id>
claim_refs:
  - claim_id: <claim id>
```

Use the evidence index to answer:

- "Which evidence supports this node?"
- "Which chunks support this edge?"
- "Which evidence came from this resource?"
- "Which chunks should be vectorized or lexically searched?"

### 8. Content-bearing node contract

Before ingest, classify nodes into two lanes:

1. **Structural/domain nodes**
   - Examples: `Species`, `CourseFolder`, `LearningResource`, `Topic`, `Technology`, `Restaurant`, `Award`.
   - These can be written with the structural domain bulk tools.

2. **Content-bearing nodes**
   - Examples: `TextChunk`, `NotebookCell`, `CodeCell`, `MarkdownCell`, `Slide`, `TranscriptSegment`, `DocumentChunk`.
   - These must be written with source-aware ingest.

For every content-bearing node:

- Persist full canonical text/content in DuckDB `source_documents`.
- Keep graph properties lightweight: identifiers, labels, bounded preview, source metadata, and domain fields only.
- Require graph linkage fields:
  - `source_id`
  - `chunk_id`
  - `content_hash`
  - `modality`
- Use `ontology_content_detail` to retrieve source text, hash status, and vector ledger state.

Recommended source metadata:

```yaml
source_id: <stable pack-scoped source id>
metadata:
  pack_id: <pack id>
  node_id: <domain node id>
  domain_label: <domain label>
  chunk_id: <stable chunk id>
  content_hash: <sha256 of persisted source text>
  modality: text|code|notebook_cell|slide|dataset_column|image|audio|video|binary_metadata
  source_file: <raw file path>
  source_record_id: <raw record or segment id>
  extraction_rule: <rule id>
  data_quality_tier: <tier>
```

### 9. Ingest with little-crab MCP

Use little-crab MCP write tools where available:

- For structural/domain nodes:
  - `ontology_domain_bulk_add_nodes`
  - fallback: `ontology_bulk_add_nodes` only if the domain projection tool is unavailable
- For domain edges:
  - `ontology_domain_bulk_add_edges`
  - fallback: `ontology_bulk_add_edges` only if the domain projection tool is unavailable
- For content-bearing nodes:
  - `ontology_pack_content_ingest`
  - then verify with `ontology_content_detail`

If little-crab's current write surface requires MetaOntology compatibility fields, provide them as compatibility metadata while preserving the domain graph as the semantic/API contract.

### 10. Validate

Validation must include:

- `ontology_graph_schema` result
- representative domain query results through `ontology_cypher_readonly`
- content detail samples through `ontology_content_detail`
- node identity collisions
- dangling edges
- invalid from/to relation pairs
- missing required properties
- missing `source_id` / `chunk_id` / `content_hash` on content-bearing nodes
- `content_hash` drift between graph/source metadata and source text
- vector ledger status for vectorized modalities when vectorization is enabled
- provenance gaps
- row counts for the five representative queries
- `ontology_evidence_lookup` samples when the tool exists
- `ontology_retrieve_detail` branch receipts when retrieval tools exist
- graph/vector/lexical/source-detail balance for natural-language questions

### 11. Final report

Report:

- raw sources inspected
- MCP tools used
- domain node schema
- domain relation schema
- raw-to-graph mapping rules
- representative Cypher queries
- content-bearing node counts and source linkage counts
- sample `ontology_content_detail` evidence
- sample `ontology_evidence_lookup` evidence when available
- validation evidence
- rejected schema assumptions
- remaining risks

## Output shape

Use this shape unless the user asks otherwise:

```markdown
## Crab Graph Plan

### Raw sources
...

### 9-space semantic lens
...

### Domain graph SSOT schema
...

### Raw-to-graph rules
...

### Representative Cypher
...

### little-crab MCP checkpoints
...

### Validation
...

### Risks
...
```
