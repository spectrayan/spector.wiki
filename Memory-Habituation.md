title: "Habituation — Anti-Filter Bubble"
description: "How HabituationPenalty prevents repetitive recall by attenuating scores for frequently-returned memories."

## The Problem

Without habituation, an AI agent repeatedly recalls the same "most relevant" memories — creating a **filter bubble**. If memory A has the highest similarity score, it dominates every recall, crowding out potentially useful but slightly-less-similar memories.

```
Query 1: "database issues" → [A, B, C, D, E]     ← A dominates
Query 2: "database issues" → [A, B, C, D, E]     ← Same results!
Query 3: "database issues" → [A, B, C, D, E]     ← Filter bubble
```

### With Habituation

```
Query 1: "database issues" → [A, B, C, D, E]     ← Fresh results
Query 2: "database issues" → [B, C, A, D, F]     ← A drops, F emerges
Query 3: "database issues" → [C, F, B, G, D]     ← New memories surface
```


## Integration with RecallPipeline

Habituation is applied at **Step 5** of the recall pipeline — after scoring but before final ranking:

```java
// In RecallPipeline.recall()

// Step 5: Apply habituation penalty (anti-filter-bubble)
for (int i = 0; i < allResults.size(); i++) {
    CognitiveResult r = allResults.get(i);
    float habPenalty = habituationPenalty.recordAndComputePenalty(r.id());
    if (habPenalty < 1.0f) {
        allResults.set(i, new CognitiveResult(
            r.id(), r.text(), r.score() * habPenalty, 
            r.importance(), r.ageDays(),
            r.recallCount(), r.valence(), r.memoryType(), r.source(),
            r.synapticTags(), r.decayFactor(), r.ltpAdjustedDecay()));
    }
}
```

**Key**: The penalty multiplies the `score()` field — it doesn't modify the underlying memory. Habituation is a recall-time effect, not a storage-time effect.


## Next Steps

- :material-cancel: [**Inhibition — Suppression**](inhibition.md) — explicit memory blocking
- :material-link: [**Hebbian — Association Learning**](hebbian.md) — how co-activation creates associations
- :material-lightning-bolt: [**6-Phase Scoring Pipeline**](scoring-pipeline.md) — the full recall pipeline
