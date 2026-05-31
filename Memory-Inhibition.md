title: "Inhibition — Suppression"
description: "SuppressionSet enables explicit memory blocking — the digital equivalent of motivated forgetting."

## The Concept

Suppression is different from forgetting:

| Operation | Method | Effect | Reversible? |
|---|---|---|---|
| **Forget** | `memory.forget(id)` | Tombstones the record — permanently excluded from all scans | No |
| **Suppress** | `memory.suppress(id, reason)` | Adds to suppression set — excluded from recall results | **Yes** |

Tombstoning modifies the off-heap flags byte (bit 0 = 1). Suppression maintains a separate in-memory set — the underlying memory is untouched and can be un-suppressed later.


## Integration with RecallPipeline

Suppression is checked at **Step 4** of the recall pipeline — after scoring but before habituation:

```java
// Step 4: Filter suppressed memories (inhibition)
allResults.removeIf(r -> suppressionSet.isSuppressed(r.id()));
```

**Timing matters**: Suppression is checked *after* the CognitiveScorer completes. This means suppressed memories still consume SIMD cycles during scoring. For high-frequency suppression scenarios, consider using `forget()` instead.


## Suppression vs. Tombstone

```mermaid
graph TB
    subgraph "Suppress (Reversible)"
        S1["memory.suppress(id)"] --> S2["SuppressionSet.add(id)"]
        S2 --> S3["Recall Pipeline<br/>Step 4: removeIf(suppressed)"]
        S3 --> S4["Can unsuppress(id)"]
    end
    
    subgraph "Forget (Permanent)"
        F1["memory.forget(id)"] --> F2["flags byte |= 0x01<br/>(tombstone bit)"]
        F2 --> F3["CognitiveScorer<br/>Phase 1: skip immediately"]
        F3 --> F4["Permanent — cannot undo"]
    end
    
    style S4 fill:#2ecc71,color:white
    style F4 fill:#e74c3c,color:white
```

**Performance difference**: Tombstoned memories are skipped in Phase 1 of the scorer (~1 cycle). Suppressed memories go through the full 6-phase scoring pipeline and are only filtered at Step 4 of the recall pipeline. For bulk suppression, `forget()` is more efficient.

