title: System Architecture
description: "Package hierarchy, data flow, and extensibility model for Spector Memory."

## Extensibility

| Component | Extension point | What you can customize |
|---|---|---|
| `SpectorMemory` | Single entry point for all operations | Configure tiers, capacities, embedding providers |
| `TierStore` interface | Add new memory tiers | Implement the interface + register in `TierRouter` — no other changes needed |
| `AbstractTierStore` | Common tier lifecycle | Extend for new off-heap tier stores with Arena/segment management |
| `RecallListener` | Post-recall hooks | Add async listeners for co-activation tracking, logging, metrics |
| `CognitiveIngestionTarget` / `RecallPipeline` | Discrete processing steps | Each step is independently testable and replaceable |


## Data Flow: Recall

The recall pipeline executes parallel tier scans using Virtual Threads:

```mermaid
sequenceDiagram
    participant App as Application
    participant RP as RecallPipeline
    participant EP as EmbeddingProvider
    participant PS as ProspectiveScheduler
    participant CT as ConcurrentTasks
    participant CS as CognitiveScorer
    participant SS as SuppressionSet
    participant HP as HabituationPenalty
    participant HG as HebbianGraph
    participant TC as TemporalChain
    participant EG as EntityGraph

    App->>RP: recall("query", options)
    
    Note over RP: Step 1: Embed query
    RP->>EP: embed("query")
    EP-->>RP: float[4096]
    
    Note over RP: Step 2: Prospective reminders
    RP->>PS: collectDue()
    PS-->>RP: due reminders
    
    Note over RP: Step 3: Parallel tier scanning
    RP->>CT: forkJoinAll(scanTasks)
    
    par Working Memory
        CT->>CS: score(workingSegment, ...)
    and Episodic Partition 1
        CT->>CS: score(partition1, ...)
    and Episodic Partition 2
        CT->>CS: score(partition2, ...)
    and Semantic
        CT->>CS: score(semanticSlab, ...)
    and Procedural
        CT->>CS: score(proceduralSegment, ...)
    end
    
    CS-->>RP: List<ScoredRecord>
    
    Note over RP: Step 4: Filter suppressed
    RP->>SS: isSuppressed(id)?
    
    Note over RP: Step 5a: Habituation penalty
    RP->>HP: recordAndComputePenalty(id)
    
    Note over RP: Step 5b: STDP causal boost
    RP->>RP: CoActivationTracker.getPredictiveStrength()
    
    Note over RP: Step 5c: Hebbian spreading activation
    RP->>HG: activateNeighbors(seedIdx, depth=2)
    HG-->>RP: graph-activated memory indices
    
    Note over RP: Step 5d: Temporal chain extension
    RP->>TC: followForward/Backward(idx, maxHops=3)
    TC-->>RP: temporally-linked memory indices
    
    Note over RP: Step 5e: Entity graph traversal
    RP->>EG: extract query entities → BFS 2-hop
    EG-->>RP: entity-linked memory indices
    
    Note over RP: Step 6: Merge, dedup, sort → final top-K
    RP-->>App: List<CognitiveResult>
    
    Note over RP: Step 7: Async listeners (Virtual Thread)
    RP->>RP: notify(HebbianListener, LtpListener)
```


## The 32-Byte Cognitive Record

Every memory is stored as a fixed-size binary record in off-heap memory:

```
┌──────────────────────────────────────────────────────────┐
│                   32-Byte Synaptic Header                 │
├────────────┬──────────┬──────────┬────────┬──────────────┤
│ timestamp  │ synaptic │ exactNorm│ import │ centroidId   │
│ 8 bytes    │ tags     │ 4 bytes  │ ance   │ 4 bytes      │
│ (offset 0) │ 8 bytes  │ (off 16) │ 4 bytes│ (offset 24)  │
│            │ (off 8)  │          │(off 20)│              │
├────────────┴──────────┴──────────┴────────┼──────┬───┬───┤
│                                           │recall│val│flg│
│              (continued)                  │count │enc│s  │
│                                           │2B    │1B │1B │
│                                           │off 28│o30│o31│
├───────────────────────────────────────────┴──────┴───┴───┤
│              Quantized Vector (N bytes)                   │
│              INT8 values, 32-byte aligned                 │
└──────────────────────────────────────────────────────────┘
```

**Total record size** = 32 (header) + N (quantized vector bytes), aligned to 32 bytes.

At 768 dimensions (INT8): **32 + 768 = 800 bytes/memory** — 50,000 memories fit in 40 MB of off-heap RAM.

