title: Getting Started
description: "Set up Spector Memory in 5 minutes — from Maven dependency to your first remember/recall cycle."

## Prerequisites

| Requirement | Version | Notes |
|---|---|---|
| **JDK** | 25+ | OpenJDK with Vector API incubator |
| **Maven** | 3.9+ | Build tool |
| **Ollama** | Latest | For real embeddings (optional — mock provider works for testing) |

## Maven Dependency

```xml
<dependency>
    <groupId>com.spectrayan</groupId>
    <artifactId>spector-memory</artifactId>
    <version>0.1.0-SNAPSHOT</version>
</dependency>

<!-- Ollama embedding provider (optional) -->
<dependency>
    <groupId>com.spectrayan</groupId>
    <artifactId>spector-embed-ollama</artifactId>
    <version>0.1.0-SNAPSHOT</version>
</dependency>
```

## JVM Flags

Spector Memory uses the Vector API (incubator) for SIMD acceleration:

```bash
java --add-modules jdk.incubator.vector \
     --enable-native-access=ALL-UNNAMED \
     --enable-preview \
     -jar your-app.jar
```

> **Tip:** Maven Surefire
    These flags are already configured in the parent `pom.xml`. Tests run out of the box with `mvn test`.


## Core Operations

### Remember (Ingestion)

```java
// Async — returns CompletableFuture
CompletableFuture<Void> future = memory.remember(
    "unique-id",                    // Unique memory identifier
    "The text content to remember", // Raw text (will be auto-embedded)
    MemoryType.EPISODIC,            // Cognitive tier
    MemorySource.USER_STATED,       // Provenance
    "tag1", "tag2", "tag3"          // Synaptic tags (Bloom filter encoded)
);
future.get(); // Block if needed
```

### Recall (Retrieval)

```java
List<CognitiveResult> results = memory.recall("query text",
    RecallOptions.builder()
        .topK(10)                              // Max results
        .synapticFilter("java", "debugging")   // Bloom filter pre-screen
        .minImportance(0.3f)                   // Importance threshold
        .memoryTypes(MemoryType.EPISODIC,      // Tier filter
                     MemoryType.SEMANTIC)
        .minValence((byte) -50)                // Emotional range
        .maxValence((byte) 50)
        .alpha(0.6f)                           // Similarity weight
        .beta(0.4f)                            // Importance × decay weight
        .build());
```

### Forget & Suppress

```java
// Permanent: tombstone the memory (excluded from all future scans)
memory.forget("memory-id");

// Temporary: suppress from recall (can be un-suppressed later)
memory.suppress("memory-id", "Not relevant to current task");
```

### Introspect

```java
// Memory health statistics
int total = memory.totalMemories();
var stats = memory.introspect();
```


## Next Steps

- :material-brain: [**System Architecture**](architecture.md) — understand the full package hierarchy
- :material-lightning-bolt: [**6-Phase Scoring Pipeline**](scoring-pipeline.md) — how recall actually works under the hood
- :material-head-cog: [**Biological Systems**](cortex.md) — explore each brain region
- :material-speedometer: [**Performance**](performance.md) — benchmarks and optimization techniques
