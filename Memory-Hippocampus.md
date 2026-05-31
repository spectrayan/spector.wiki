title: "Hippocampus — Sleep Consolidation"
description: "How ReflectDaemon consolidates episodic memories into semantic knowledge during 'sleep' — K-Means clustering, tombstone compaction, and partition rebuild."

## The Two Mechanisms

### 1. ReflectDaemon — Sleep Consolidation

The `ReflectDaemon` performs K-Means clustering on episodic memories to extract semantic knowledge:

```mermaid
sequenceDiagram
    participant RD as ReflectDaemon
    participant EP as EpisodicMemoryStore
    participant CS as CognitiveScorer
    participant SE as SemanticMemoryStore
    participant MI as MemoryIndex

    Note over RD: Circadian trigger (configurable interval)
    RD->>EP: partitions().filter(SEALED)
    
    loop Each sealed partition
        RD->>EP: Read all records from partition
        Note over RD: K-Means clustering on header features
        RD->>RD: Cluster by (synapticTags AND, importance AVG)
        
        loop Each cluster (size ≥ threshold)
            Note over RD: Compute centroid header
            RD->>RD: Merge synaptic tags (AND across cluster)
            RD->>RD: Average importance, max valence
            RD->>SE: Write consolidated semantic record
            RD->>MI: Register new semantic memory
        end
        
        RD->>EP: Mark partition as REFLECTABLE
    end
```

**Key behaviors**:

- **Tag merging**: Uses bitwise AND across the cluster — only common tags survive, representing the shared theme
- **Importance averaging**: The consolidated memory inherits the mean importance of its source episodes
- **Minimum cluster size**: Small clusters (noise) are not promoted — only patterns are

!!! example "Example: Consolidation in Action"
    An agent encounters 15 episodic memories tagged `[database, connection, error]` over a week. The ReflectDaemon clusters them and promotes a single semantic memory: *"Database connection issues are recurring — check connection pool sizing and timeout settings."*


## Circadian Trigger

The ReflectDaemon runs on a configurable schedule. During ingestion, the `CognitiveIngestionTarget` checks if it's time for a consolidation cycle:

```java
// In CognitiveIngestionTarget — after each write
private void checkCircadianTrigger() {
    long now = System.currentTimeMillis();
    if (now - lastReflectMs > reflectIntervalMs) {
        lastReflectMs = now;
        reflectDaemon.reflect();
    }
}
```

The default interval is 24 hours — matching the biological circadian cycle. For testing, it can be set to any duration.


## ReflectReport

Each consolidation cycle produces a `ReflectReport` summarizing what happened:

```java
public record ReflectReport(
    int partitionsProcessed,
    int memoriesConsolidated,
    int semanticMemoriesCreated,
    long durationMs
) {}
```

This can be logged, monitored, or exposed via the `MemoryIntrospector` for observability.

