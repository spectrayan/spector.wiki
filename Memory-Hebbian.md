title: "3-Layer Cognitive Graph"
description: "HebbianGraph, TemporalChain, and EntityGraph — three biologically-inspired off-heap graph structures that augment vector recall with associative, temporal, and relational signals."

## Architecture Overview

```mermaid
graph TB
    subgraph "RecallPipeline"
        RP["Vector Search → 6-Phase Scoring → Top-K Seed Set"]
    end

    RP --> S5c["Step 5c: Hebbian<br/>Spreading Activation"]
    RP --> S5d["Step 5d: Temporal<br/>Chain Extension"]
    RP --> S5e["Step 5e: Entity<br/>Graph Traversal"]

    S5c --> M["Merge & Dedup → Re-sort → Final Top-K"]
    S5d --> M
    S5e --> M

    subgraph "Layer 1 — Hebbian Association"
        HG["HebbianGraph<br/>164B/node, off-heap"]
        CAT["CoActivationTracker<br/>OffHeapPairTable + OffHeapEdgeTable"]
    end

    subgraph "Layer 2 — Entity-Relationship"
        EG["EntityGraph<br/>64B/entity, 12B/edge"]
        EX["EntityExtractor SPI<br/>LLM / NoOp / Custom"]
    end

    subgraph "Layer 3 — Temporal Causal"
        TC["TemporalChain<br/>16B/node, linked list"]
    end

    S5c --> HG
    S5c --> CAT
    S5d --> TC
    S5e --> EG

    style RP fill:#4a90d9,color:white
    style M fill:#00b894,color:white
    style HG fill:#e74c3c,color:white
    style EG fill:#9b59b6,color:white
    style TC fill:#f39c12,color:white
```

> **Tip:** Graceful Degradation
    Each graph step is **additive** — it can only ADD candidates to the result set, never remove. If a graph is null, empty, or throws an exception, the step is a no-op. Zero risk of regression.


## Layer 2: Entity-Relationship Graph

> *"What was the budget of the project managed by the person who met with me yesterday?"*

The `EntityGraph` stores **typed entities** (PERSON, PROJECT, ORG, ...) and **typed relations** (MANAGES, AUTHORED, PART_OF, ...) extracted from ingested text. This enables **multi-hop knowledge traversal** that pure vector similarity cannot achieve.

### Entity Extraction

Entities are extracted at ingestion time via the `EntityExtractor` SPI:

| Mode | Implementation | Description |
|---|---|---|
| `NONE` (default) | `NoOpEntityExtractor` | No extraction — graph features disabled |
| `LLM` | `LlmEntityExtractor` | Uses `TextGenerationProvider` with a structured prompt |
| `CUSTOM` | User-provided | Any custom `EntityExtractor` implementation |

```java
// Enable LLM entity extraction via Builder
SpectorMemory.builder()
    .entityExtractionMode(EntityExtractionMode.LLM)
    .textGenerationProvider(provider)
    .build();
```

### Type System

**22 Entity Types:**
`PERSON`, `ORGANIZATION`, `PROJECT`, `CONCEPT`, `EVENT`, `LOCATION`, `TOOL`, `SKILL`, `DOCUMENT`, `API`, `DATABASE`, `FRAMEWORK`, `PROTOCOL`, `METRIC`, `ROLE`, `TEAM`, `PRODUCT`, `SERVICE`, `WORKFLOW`, `DECISION`, `RISK`, `OTHER`

**21 Relation Types:**
`MANAGES`, `AUTHORED`, `ATTENDED`, `PART_OF`, `RELATED_TO`, `CAUSES`, `DEPENDS_ON`, `USES`, `CREATED`, `MENTIONS`, `MEMBER_OF`, `ASSIGNED_TO`, `REPORTED_BY`, `BLOCKED_BY`, `IMPLEMENTS`, `EXTENDS`, `TESTED_BY`, `DEPLOYED_TO`, `MONITORS`, `TRIGGERS`, `OTHER`

### Off-Heap Layout

**Entity Node (64 bytes, 8-byte aligned):**
```
[type:1B][pad:7B][nameHash:8B][memRef0:4B][memRef1:4B][memRef2:4B][memRef3:4B]
[refCount:4B][degree:4B][edgeStart:4B][pad:20B]
```

**Entity Edge (12 bytes):**
```
[targetId:4B][relationType:4B][weight:4B]
```

**Traversal:** BFS with typed edge filtering, max 32 edges per entity, max 4 memory references per entity.

**Pipeline integration:**

- **Ingestion (Step 9d):** Extract entities from text → `entityGraph.addEntity(name, type)` → `entityGraph.linkEntityToMemory(eid, memoryIdx)` → `entityGraph.addRelation(fromEid, toEid, relationType)`
- **Recall (Step 5e):** Extract entities from query → find in graph by name → 2-hop BFS → collect `memoriesForEntity(eid)` → add to result set with 0.25× attenuation per hop
- **Persistence:** `ENTG` magic header with on-heap nameIndex reconstruction on load


## Persistence

All graph components persist alongside episodic partitions in DISK mode:

| Component | File | Magic | Format |
|---|---|---|---|
| HebbianGraph | `hebbian.graph` | `HGPH` | 16B header + raw segment bytes |
| CoActivationTracker | `coactivation.dat` | `COAX` | 16B header + pair table + edge table + hash→tag map |
| EntityGraph | `entity.graph` | `ENTG` | 16B header + entity segment + edge segment + name index |
| TemporalChain | `temporal.chain` | `TPCH` | 16B header + raw segment bytes |

All use chunked 64KB FileChannel I/O to avoid `ByteBuffer` overflow on large segments.


## Memory Budget

| Layer | Per-Node | At 100K memories | At 1M memories |
|---|---|---|---|
| Hebbian (L1) | 164B | 16.4 MB | 164 MB |
| CoActivation | ~1MB total | ~1 MB | ~1 MB |
| Entity (L2) | ~64B + edges | ~8 MB | ~80 MB |
| Temporal (L3) | 16B | 1.6 MB | 16 MB |
| **Total** | | **~27 MB** | **~261 MB** |

This is small compared to the vector store (100K × 768-dim × 1B quantized = 75 MB).


## Next Steps

- :material-lightning-bolt: [**6-Phase Scoring Pipeline**](scoring-pipeline.md) — the SIMD hot-loop that produces the seed set
- :material-sleep: [**Habituation — Anti-Filter Bubble**](habituation.md) — preventing repetitive recall
- :material-head-cog: [**Dopamine — Surprise Detection**](dopamine.md) — auto-importance scoring
- :material-brain: [**Architecture**](architecture.md) — how graphs fit in the full pipeline
