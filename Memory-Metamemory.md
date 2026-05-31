title: "Metamemory — Self-Reflection"
description: "MemoryIntrospector provides self-reflective analytics — the agent's ability to reason about its own memory health."

## MemoryIntrospector

The `MemoryIntrospector` provides analytics and health metrics for the memory system:

```java
public final class MemoryIntrospector {

    /**
     * Returns per-tier memory counts.
     */
    public Map<MemoryType, Integer> countsByTier() { ... }

    /**
     * Returns the most common synaptic tags across all memories.
     * Useful for understanding what topics dominate the agent's memory.
     */
    public Map<String, Integer> tagDistribution() { ... }

    /**
     * Returns importance distribution statistics.
     */
    public DoubleSummaryStatistics importanceStats() { ... }

    /**
     * Returns memories with the highest recall counts
     * (most frequently accessed — potential habituation candidates).
     */
    public List<CognitiveResult> mostRecalled(int topK) { ... }

    /**
     * Returns the oldest active memories (potential consolidation candidates).
     */
    public List<CognitiveResult> oldestActive(int topK) { ... }
}
```


## Next Steps

- :material-sync: [**Sync — Persistence & Replication**](sync.md) — WAL and CRDT merge
- :material-brain: [**Architecture**](architecture.md) — system overview
